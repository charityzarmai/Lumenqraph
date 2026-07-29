# Contributing

Before contributing, please review the [Troubleshooting & FAQ guide](docs/TROUBLESHOOTING.md) for details on common operational issues and setup challenges.

## Security

Please report security vulnerabilities responsibly by following our [Security Policy](SECURITY.md). Do not open public issues for security-related concerns.

## Dev setup

```bash
cp .env.example .env
docker compose up -d          # Postgres
cargo run -p lumenqraph-indexer
cargo run -p lumenqraph-api
```

## Before you push

```bash
cargo fmt --all
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo audit
cargo deny check
```

The `cargo audit` and `cargo deny check` commands verify dependency security and license compliance. These must pass in CI; running them locally catches issues before pushing.

### Postgres-backed tests

`cargo test --workspace` skips anything marked `#[ignore]`, which is every test
that needs a real database (retention pruning, contract-spec versioning, webhook
enqueue). To run the full suite including these tests, use:

```bash
make test-db
```

This command automatically:
- Starts the local Postgres container via `docker compose up -d`
- Sets `TEST_DATABASE_URL` to point to the local database
- Runs all ignored tests with proper isolation

Alternatively, to run against a custom database:

```bash
docker run -d --rm --name lq-test-pg \
  -e POSTGRES_PASSWORD=pw -e POSTGRES_DB=lumenqraph -p 55433:5432 postgres:16-alpine

export TEST_DATABASE_URL=postgres://postgres:pw@localhost:55433/lumenqraph
cargo test -p lumenqraph-indexer  -- --ignored
cargo test -p lumenqraph-webhooks -- --ignored
cargo test -p lumenqraph-api      -- --ignored
cargo test -p lumenqraph-mcp      -- --ignored
```

**Note**: Each test now provisions its own isolated Postgres schema (unique UUID
name), so they are safe to run in parallel and cannot corrupt each other. The old
`--test-threads=1` requirement has been removed.

CI runs all of the above against a Postgres service.

## Conventions

- Shared types and decoding live in `lumenqraph-core`; don't duplicate models.
- DB writes must stay idempotent (key on `event_id`).
- New schema changes go in a new numbered `migrations/NNNN_*.sql` — never edit an
  applied migration.
- Keep raw base64 alongside any decoded representation; decoding is best-effort
  and must never break ingestion.

## Security Considerations

When contributing code, especially around authentication, cryptography, or sensitive data:

1. Use constant-time comparison for secrets and signatures (see [SECURITY.md](SECURITY.md))
2. Never hardcode secrets or API keys
3. Validate all user inputs and external data
4. Avoid leaking sensitive information in error messages
5. Keep dependencies up to date and audit transitive dependencies
