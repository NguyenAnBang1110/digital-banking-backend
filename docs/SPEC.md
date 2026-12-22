# Specification: week 1 skeleton

Status: draft, under review.

## Goal

Anyone can clone the repository, run one command, and get a running service connected to a real database.

## Acceptance criteria

1. `docker compose up --build --wait` succeeds on a machine that has only Docker.
2. `GET /actuator/health/readiness` returns 200, with the `db` component `UP`.
3. When the database stops, readiness returns 503 and liveness stays 200.
4. Data survives `docker compose down` followed by `up`.
5. CI checks criteria 1 and 2 on every pull request.

## Out of scope for week 1

- Tables and migrations: week 2, once the data model exists.
- REST endpoints, JPA, security and Testcontainers: later weeks.

## Decisions to review

| Decision | Reason | Alternative |
|---|---|---|
| Java 21 | LTS, and has virtual threads for the week 5 benchmark | Java 25, the newer LTS |
| Maven | Common in enterprise Spring projects | Gradle |
| One module, packages by feature | Transfers need one database transaction. Splitting services now would add distributed transactions for no benefit | Microservices |
| `spring-boot-starter-jdbc` only | Nothing to map yet. JPA arrives with the first entity | Add JPA now |
| Database in readiness, not in liveness | A database outage should stop traffic, not restart healthy instances | Database in both |

## Open questions

1. How should money be stored: `NUMERIC(19,4)` or `BIGINT` minor units? VND has no minor unit in practice, USD has two.
2. Is an account balance a stored column, or derived from ledger entries?
