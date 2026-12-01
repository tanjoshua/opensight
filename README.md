# OpenSight

**🌐 [opensight.app](https://opensight.app)**

Automated generative engine optimization (GEO) platform that monitors how local businesses appear in ChatGPT answers and turns that evidence into prioritized steps to improve their visibility.

Go application with an embedded React/Vite UI, backed by Postgres and River. The static marketing site lives in `marketing/` and is deployed separately.

## Screenshots

Real production data from one monitored business, Roots Advanced Endodontics (a specialist root-canal clinic in Singapore), across six weekly runs from August to September 2026.

![OpenSight landing page](docs/screenshots/01-landing.png)

**Visibility brief.** How often ChatGPT recommends the business compared with its top competitors, run over run, and which questions it gained or lost since the previous run.

![Visibility brief](docs/screenshots/02-brief.png)

<details>
<summary>Full brief, including evidence, cited sources, and recurring themes</summary>

![Full visibility brief](docs/screenshots/03-brief-full.png)

</details>

**Answer evidence.** Each ChatGPT answer as it was returned, with the business and its competitors highlighted, where the business ranked, the sentiment, and the sources ChatGPT cited.

![Answer evidence for one question](docs/screenshots/04-answer-evidence.png)

**Questions.** The customer questions checked in every run, with mention, rank, sentiment, and a trend across runs.

![Monitored questions](docs/screenshots/05-questions.png)

**Competitors.** Businesses found in the answers, ranked by how often they appear, with alias matching.

![Competitors](docs/screenshots/06-competitors.png)

**Next actions.** Prioritized fixes from the site audit and the answers, each with what was found and what to do.

![Next actions](docs/screenshots/07-next-actions.png)

**Visibility checklist.** Every check from the latest crawl of the business's website.

![Visibility checklist](docs/screenshots/08-checklist.png)

**Monitoring history.** Each weekly run, with every response that produced its numbers.

![Monitoring history](docs/screenshots/09-history.png)

![Single run](docs/screenshots/10-run.png)

## Local setup

Prerequisites: Go 1.26.5, Node.js 22+, Docker with Compose, and the Stripe CLI.

```sh
cp .env.example .env
npm --prefix web ci
npm --prefix marketing ci
```

Fill in `.env` with Stripe sandbox credentials, a sandbox Starter Price, a pre-provisioned Billing Portal Configuration ID, and a Google OAuth client (`GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` — sign-in is Google-only; create a Web application client with `http://localhost:5173/auth/google/callback` as an authorized redirect URI). Apply the portal settings and forward webhooks:

```sh
go run ./cmd/opensight stripe portal-config
stripe listen --forward-to localhost:8080/webhooks/stripe
```

Put the webhook signing secret printed by Stripe into `STRIPE_WEBHOOK_SECRET`, then start the stack:

```sh
make up
```

This starts PostgreSQL, applies application and River migrations, and runs the unified app, app UI, and marketing site. The command prints local URLs when everything is ready. Press `Ctrl+C` to stop native processes; run `make down` to stop Docker services.

For a ready-to-use local account, seed a comped account for your own Google identity:

```sh
EMAIL=you@gmail.com make seed-dev
```

Sign in with that Google account at `http://localhost:5173/login` and complete onboarding normally. The default prompt runner is a no-cost stub.

## Operator commands

Run commands from source as shown below. Against a built or production deployment, invoke the same arguments with its binary instead, for example `/opensight migrate` or `docker compose exec app /opensight migrate`. Commands act on the environment supplied to that process; verify `DATABASE_URL` and Stripe configuration before running them in production.

```sh
# Apply pending application and River migrations. Serve does not migrate automatically.
go run ./cmd/opensight migrate

# Create an operator-provisioned account.
go run ./cmd/opensight account create --name "Acme Clinic"

# Grant a person access. No password or invitation email is sent; the person's
# first Google sign-in links the global identity by email.
go run ./cmd/opensight account member add \
  --account <account_id> \
  --email owner@example.com \
  --role owner

# Create an active business from YAML/JSON and enqueue its first monitoring run.
go run ./cmd/opensight business create \
  --account <account_id> \
  --file path/to/business.yaml

# Re-run analysis and assessment for an existing raw run without re-executing prompts.
go run ./cmd/opensight run reanalyze \
  --account <account_id> \
  --run <run_id>

# Apply the repository-owned settings to STRIPE_PORTAL_CONFIGURATION_ID.
go run ./cmd/opensight stripe portal-config
```

`account create` creates a **comped** Starter account with full access and no Stripe objects. It is intended for internal or operator-provisioned accounts, not normal paying customers. `business create` immediately starts monitoring and may incur OpenAI cost when `PROMPT_RUNNER_MODE=openai`.

## Development commands

```sh
make test              # unit tests; no infrastructure required
make test-db           # create/reset the integration-test database
make test-integration  # migrate and run DB-backed tests
make lint
make build             # writes bin/opensight
make proto             # regenerate protobuf/Connect code
make sqlc              # regenerate database query code
```

See [docs/dev.md](docs/dev.md) for configuration, integration tests, code generation, and lower-level stack commands. Product and technical plans live in [docs/prd.md](docs/prd.md) and [docs/design/](docs/design/).
