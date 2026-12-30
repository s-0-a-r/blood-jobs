# blood-jobs

An experimental local job queue HTTP API written in Blood `v0.0.27`. It combines pure-Blood SQLite (`sql.sqlite` and `bsqlite`), `@derive(http.Api)`, `needs` and `provide` loopback tests, and `verify` model checking in one package. Blood `v0.0.27` is pre-alpha, so do not use this service in production.

## Setup

Install Blood `v0.0.27` locally through `mise.toml`.

```sh
mise trust && mise install
```

## Verify

Run typechecking, tests, and lint checks.

```sh
mise exec -- blood check
mise exec -- blood test
mise exec -- blood lint
```

## Build and run

Build the native binary and start the server with `PORT` and `DB_PATH`.

```sh
mise exec -- blood build blood_jobs.main -o ./blood-jobs
PORT=8080 DB_PATH=./blood-jobs.db ./blood-jobs
```

## Endpoints

The `JobApi` service in `api.blood` defines nine routes.

- `GET /health`
- `GET /jobs`
- `POST /jobs`
- `GET /jobs/{id}`
- `POST /jobs/{id}/claim`
- `POST /jobs/{id}/complete`
- `POST /jobs/{id}/fail`
- `POST /jobs/{id}/retry`
- `GET /jobs/{id}/events`
