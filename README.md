# Diecast Ledger: Backend

API backend for Diecast Ledger, built with Rails in API-only mode.

> **Status:** early setup. The app has a health check, but no domain models or
> endpoints yet.

## Stack

- Ruby 3.4.13, Rails 8.1 (API-only)
- PostgreSQL 16
- Solid Queue, Solid Cache and Solid Cable
- Puma, with Thruster in the production image
- Kamal for deployment
- Minitest, RuboCop (rails-omakase), Brakeman and bundler-audit

## Getting started

### Dev container (recommended)

1. Open the repo in an editor that supports dev containers and reopen it in the
   container. The first build runs `bin/setup --skip-server`, which installs
   gems and prepares the database.
2. Start the server inside the container:

   ```sh
   bin/rails server -b 0.0.0.0
   ```

Ports 3000 (API) and 5432 (Postgres) are forwarded to your machine.

While the container is running, you can also run commands from the repo root on
the host:

```sh
docker compose -f .devcontainer/compose.yaml exec rails-app bin/rails test
```

### Without a container

You need Ruby 3.4.13 and a running PostgreSQL server.

```sh
bin/setup    # installs gems, prepares the database, starts the server
```

By default the app connects over the local Postgres socket as your OS user. If
you set `DB_HOST`, it connects to that host with username and password
`postgres` (see `config/database.yml`).

## Health check

```sh
curl -i http://localhost:3000/up
```

Returns `200` if the app boots without exceptions, otherwise `500`.

## Tests and checks

```sh
bin/rails test       # tests
bin/rubocop          # style
bin/brakeman         # static security analysis
bin/bundler-audit    # gems with known vulnerabilities
bin/ci               # setup, all of the above, and a seed check
```

`bin/ci` replants the seeds in the test database. Its steps are defined in
`config/ci.rb`.

GitHub Actions runs the tests, style and security checks on pull requests and on
pushes to `main` (see `.github/workflows/ci.yml`).

## Deployment

The app deploys with [Kamal](https://kamal-deploy.org). `config/deploy.yml` is
not ready for production yet. Before the first deploy:

- Replace the placeholder server (`192.168.0.1`) and registry
  (`localhost:5555`).
- Set up a PostgreSQL server and point `DB_HOST` at it.
- Add `DIECAST_LEDGER_DATABASE_PASSWORD` to `.kamal/secrets` and to `env.secret`
  in `config/deploy.yml`. Production reads its database password from it.
- Make sure `config/master.key` exists locally. Kamal reads `RAILS_MASTER_KEY`
  from it.

Then run:

```sh
bin/kamal setup     # first deploy
bin/kamal deploy    # later deploys
```

Never commit `config/master.key` or raw credentials.
