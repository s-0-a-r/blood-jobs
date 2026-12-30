# blood-jobs

An experimental local job queue HTTP API written in Blood `v0.0.27`. It combines pure-Blood SQLite (`sql.sqlite` and `bsqlite`), `@derive(http.Api)`, `needs` and `provide` loopback tests, `verify` model checking, refined types (`MaxAttempts` and `LeaseMs`), `requires` and `ensures` contracts, a `linear struct LeaseTicket`, and `@budget` allocation checks in one package. Blood `v0.0.27` is pre-alpha, so do not use this service in production.

## Setup

Install Blood `v0.0.27` locally through `mise.toml`.

```sh
mise trust && mise install
```

## Verify

Run typechecking, tests, deterministic VM fiber tests, lint checks, benchmarks, and profiles.

```sh
mise exec -- blood check
mise exec -- blood test
mise exec -- blood test --engine vm -k "deterministic"
mise exec -- blood lint
mise exec -- blood bench
mise exec -- blood profile domain.blood --prove
mise exec -- blood profile blood_jobs.profile_domain_lifecycle --alloc
```

## Build and run

Build the native binary and start the server with `PORT`, `DB_PATH`, and `REAP_INTERVAL_MS` (default `5000`; set `0` to disable background reaping).

```sh
mise exec -- blood build blood_jobs.main -o ./blood-jobs
PORT=8080 DB_PATH=./blood-jobs.db REAP_INTERVAL_MS=5000 ./blood-jobs
```

## Endpoints

The `JobApi` service in `api.blood` defines eleven routes. `POST /jobs/{id}/claim` and `POST /jobs/{id}/renew` accept an optional `lease_ms` field (default `30000`, allowed range `100` to `3600000`).

- `GET /health`
- `GET /jobs`
- `POST /jobs`
- `GET /jobs/{id}`
- `POST /jobs/{id}/claim`
- `POST /jobs/{id}/renew`
- `POST /jobs/{id}/complete`
- `POST /jobs/{id}/fail`
- `POST /jobs/{id}/retry`
- `POST /jobs/reap`
- `GET /jobs/{id}/events`

## License

This repository uses the MIT License. See [LICENSE](LICENSE).
