# digital-banking-backend

A learning-in-public banking backend: customers, accounts and money transfers, built with a focus on correctness under concurrency.

> Status: week 1. The service starts, connects to PostgreSQL and reports its health. There is no banking feature yet.

## Quick start

Requires Docker with Compose v2.

```bash
docker compose up --build --wait
curl http://localhost:8080/actuator/health/readiness
```

The response has `"status":"UP"` for both the service and its `db` component.

Stop with `docker compose down`. Add `-v` to delete the database volume as well.

## Stack

| Part | Choice |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.2 |
| Database | PostgreSQL 18 |
| Build | Maven, inside a multi-stage Docker build |

## Configuration

| Variable | Default |
|---|---|
| `DB_HOST` | `localhost` |
| `DB_PORT` | `5432` |
| `DB_NAME` | `banking` |
| `DB_USER` | `banking` |
| `DB_PASSWORD` | `banking` |

The defaults are for local development only.

## Architecture

TODO (week 4): architecture diagram.

## Roadmap

- [ ] Data model for Customer, Account and Transaction
- [ ] Customer and Account REST API
- [ ] Transfer with a concurrency test, then pessimistic and optimistic locking
- [ ] Idempotency key and audit log for transfers

## Docs

- [Specification](docs/SPEC.md)
