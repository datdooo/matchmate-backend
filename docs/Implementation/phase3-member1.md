# Member 1 Phase 3 handoff

**30 November 2026 · PostgreSQL integration · implementation through `0de8b78`**

Member 1 wired PostgreSQL row locks into the Sessions lifecycle and verified the committed booking state under concurrent requests. The handoff also covers consistent session detail reads, route access declarations, and JWT and ownership checks through HTTPS ingress. [Phase 3 checklist](../Architecture_Phase2/ke-hoach-trien-khai.md#phase-3--postgresql-integration--2324-november) · [Phase 2 handoff](member1-phase2.md)

## Booking transactions

PostgreSQL write transactions use `READ COMMITTED`. The Unit of Work acquires row locks with `SELECT ... FOR UPDATE` on the same connection as the checks and writes. The locks are held until commit or rollback. The session row serializes decisions about that game's status and capacity. The user row serializes decisions about that user's confirmed schedule across games. Taking session locks before user locks and acquiring multiple user locks in ascending ID order prevents circular waits between these operations. SQLite continues to serialize writers with `BEGIN IMMEDIATE`. [Unit of Work](../../app/db/unit_of_work.py) · [Lock design](../Architecture_Phase2/du-lieu-va-nhat-quan.md)

| Operation | Lock order and checks |
| --- | --- |
| Join | Lock the session, then the joining user. Check that the session is open and has room, the player is eligible, and there is no active participation for that session or overlapping confirmed booking. Insert a `PENDING` participation. |
| Approve or reject | Look up the session and user IDs, lock the session and then the player, and re-read the participation. Check that the caller is the host, the participation is still `PENDING`, and the session is open. Approval also rechecks eligibility, capacity, and schedule overlap before setting `ACCEPTED`. Rejection sets `REJECTED` once the decision checks pass. |
| Withdraw | Use the same session-then-player lock order. Check participation ownership, status, and session timing before cancelling an active participation. An authorized repeat returns the existing cancellation. |
| Cancel a session | Lock the session, identify users with `PENDING` or `ACCEPTED` participations, and lock those users in ascending ID order for a host's cancellation. Check authorization and timing, then cancel the session and its active participations together. |
| Create a session | Lock the host user, check the time window, venue, eligibility, and confirmed schedule, then insert the session and the host's `ACCEPTED` participation in one transaction. |

The service reads the current time after acquiring the relevant locks. A request that waits until the game starts is evaluated against that later time. In a decision or withdrawal, the first participation lookup supplies IDs for locking. The state used to make the decision is loaded after the lock wait. A `PENDING` participation consumes no capacity. [Participation service](../../app/features/sessions/participation_service.py) · [Session service](../../app/features/sessions/session_service.py) · [Lifecycle policies](../../app/features/sessions/domain/policies.py)

Session creation closes the host's overlapping `ACTIVE` matching request. Approval closes the player's overlapping `ACTIVE` matching request. Both use `MatchingRequestWriter.close_overlapping()` inside the booking transaction and record `CONFIRMED` as the closure reason. An injected failure after approval and matching closure left the participation `PENDING` and the matching request `ACTIVE`. Matching-request creation taking the same user lock is tracked under Member 3's integration work. [Matching writer](../../app/features/matching/matching_request_writer.py) · [Rollback regression](../../tests/sessions/test_api.py#L227) · [Integration checklist](../Architecture_Phase2/ke-hoach-trien-khai.md#phase-3--postgresql-integration--2324-november)

## Session detail and access checks

- **Consistent detail reads.** `GET /sessions/{session_id}` reads the session, host, venue, and roster in one PostgreSQL `REPEATABLE READ, READ ONLY` transaction. The endpoint test pauses the roster query, cancels the session through a separate request, and then resumes the read. The in-flight response shows the full pre-cancellation state. A subsequent GET shows a cancelled session with zero accepted participations and a cancelled roster. The test detected mixed state when the read was temporarily run at `READ COMMITTED`. [Detail service](../../app/features/sessions/session_detail_service.py) · [PostgreSQL endpoint test](../../tests/integration/test_member2_postgres.py#L133)
- **Explicit route policies.** The route test compares FastAPI's registered HTTP method and path pairs with `ROUTE_ACCESS`. It reports missing, stale, and invalid declarations. A temporary endpoint hidden from OpenAPI was still reported as missing a declaration. The table covers public, authenticated, and conditional `host_me` access. [Route table](../../app/features/auth/route_access.py) · [Route-policy test](../../tests/auth/test_jwt_middleware.py#L25)
- **Backend authorization through ingress.** The HTTPS demo sends missing and invalid JWTs and receives `401 UNAUTHORIZED`. A valid non-host token receives `403 FORBIDDEN` when approving, rejecting, or cancelling the session. A valid token for someone other than the participation owner receives `403` when withdrawing it. A fresh GET confirms that the denied writes left the session and participation unchanged. The host can then approve and cancel, and the owner can withdraw. [JWT middleware](../../app/features/auth/middleware.py) · [HTTPS demo checks](../../scripts/demo.py#L144)

## Verification results

On 25 November 2026, the full suite with Docker PostgreSQL finished with **415 passed** and **12 optional load tests skipped** because the load-test dependencies were absent. The four lifecycle races now run on SQLite and, when configured, on PostgreSQL. Member 2's fixture migrates a temporary database per PostgreSQL case and removes it at teardown. Each race waits for both operations to finish and checks the committed rows from a fresh database session. [Shared PostgreSQL fixture](../../tests/conftest.py#L54) · [Lifecycle race tests](../../tests/sessions/test_concurrency.py#L47)

| PostgreSQL race | Verified committed state |
| --- | --- |
| Two approvals for the last place | The host and one player are `ACCEPTED`. The losing approval returns `SESSION_FULL` and its participation stays `PENDING`. |
| One player approved into overlapping games | One participation is `ACCEPTED`. The losing approval returns `TIME_CONFLICT` and its participation stays `PENDING`. |
| Approval versus withdrawal | The player's participation ends `CANCELLED`, and the host remains the only accepted participant. A separate forced lock wait verifies that approval returns `INVALID_STATE` when withdrawal commits first. |
| Approval versus session cancellation | The session and all active participations end `CANCELLED`. |

A separate controlled PostgreSQL lock wait advanced the clock to the session start. Join returned `SESSION_ALREADY_STARTED` and inserted no participation. The HTTPS demo and ingress checks passed on a disposable Nginx, API, and PostgreSQL 17 stack with only Nginx's HTTPS port published. The existing ingress check also verified rejection of spoofed identity headers and the configured `413` and `429` responses. [Approval lock-wait test](../../tests/integration/test_member2_postgres.py#L191) · [Ingress checks](../../scripts/check_ingress.py)

## Re-run the checks

Set up the [Docker API and PostgreSQL stack](../cai-dat-va-tai.md#api-và-postgresql-trong-docker), and install `requirements-dev.txt` in the host Python environment that runs pytest. The test role needs PostgreSQL's `CREATEDB` privilege. From the repository root in Bash, start the stack and use the host-facing address to run the checks. The connection used by the API container is `postgres:5432`. [PostgreSQL Compose configuration](../../compose.postgres.yaml)

```bash
docker compose up -d --wait
(
  set -a
  . ./.env
  set +a
  export MATCHMATE_TEST_POSTGRES_URL="postgresql+psycopg://matchmate:${MEMBER2_POSTGRES_PASSWORD}@127.0.0.1:${MEMBER2_POSTGRES_PORT:-55432}/${MEMBER2_POSTGRES_DB:-matchmate_phase1}"
  unset DATABASE_URL
  python -m pytest -v tests/sessions/test_concurrency.py -k postgres
  python -m pytest -q tests/integration/test_member2_postgres.py tests/auth/test_jwt_middleware.py
)
```

Use `python -m pytest -q -rs` in the same shell block for the full suite. To reproduce the HTTPS permission checks, follow the local ingress setup and run the demo against its HTTPS URL with the generated CA. For the PostgreSQL ingress run, the disposable stack combined the ingress and PostgreSQL Compose files, placed PostgreSQL on the ingress backend network with its own address, and applied migrations and seeded venues before starting the API. [Local HTTPS setup](phase2-member3.md#15-hướng-dẫn-ingress-https-local) · [Ingress Compose](../../compose.ingress.yaml)

```bash
python -m scripts.demo --base-url https://localhost:8443 --ca artifacts/ingress-tls/fullchain.pem
python -m scripts.check_ingress --url https://localhost:8443 --ca artifacts/ingress-tls/fullchain.pem
```

Phase 4 tracks the 1,000-repetition acceptance runs for the last-place and overlapping-booking races and the create-versus-approve race. [Verification plan](../Architecture_Phase2/ke-hoach-trien-khai.md#phase-4--verification-and-delivery--2527-november)
