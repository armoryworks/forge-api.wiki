This is the wiki for **forge-api**, the .NET backend of Forge. It covers how this repository is laid out, how to add something to it, how its tests work, and the conventions the build enforces. Product-level questions — what Forge is, how capability gating behaves for an operator, how to install or harden it — belong to the [Forge hub wiki](https://github.com/armoryworks/forge/wiki), and this wiki links there rather than restating it.

## What this repo owns

forge-api is the whole server side of a Forge install: the HTTP surface that the Angular SPA, the native mobile shell and any third-party integration talk to; the domain logic behind that surface; the background jobs; the SignalR hubs; and the outbound adapters to accounting, shipping, storage, mail and AI providers. One container, one process. Hangfire runs in-process inside it, so the background workers are not a separate deployment unit.

It also owns the **EF Core model** — entity classes, `AppDbContext`, entity type configuration, repositories — but not the database's shape.

## What it deliberately does not own

| Not here | Lives in | Why it matters to you |
|---|---|---|
| The database schema | [forge-db](https://github.com/armoryworks/forge-db/wiki) | **There are no EF Core migrations in this repo and you must not add any.** A schema change starts in forge-db and arrives here as a regenerated `forge.data/Schema/forge-schema.sql` |
| The SPA and its routes | [forge-ui](https://github.com/armoryworks/forge-ui/wiki) | The HTTP contract is shared; drift shows up as a 404 in the browser, not a compile error |
| Compose files, `.env`, image builds, the schema reconcile step | [forge-deploy](https://github.com/armoryworks/forge-deploy/wiki) | How this container is configured and upgraded in the field |
| Scenario/demo test surfaces | [forge-test](https://github.com/armoryworks/forge-test/wiki) | Exercises this API from the outside |
| Telephony integration | [forge-voice](https://github.com/armoryworks/forge-voice/wiki) | Depends on this API's ingestion endpoints |

## The boot sequence, in order

Knowing this ordering explains most "it worked yesterday" failures:

1. Configuration binds. **A JWT signing key of at least 32 characters is mandatory** — nothing ships one, and startup throws without it.
2. `SchemaBootstrapper` probes for a sentinel table. **Fresh database: apply the embedded schema. Existing database: do nothing.** It never reconciles drift, which is why a stale local volume does not heal itself.
3. Reference and essential data seed; the capability catalog upserts (metadata only — an install's `Enabled` column is never overwritten); the identifier backfill runs; training content seeds.
4. The capability snapshot hydrates, and the gate middleware starts enforcing.
5. Hangfire recurring jobs register, hubs map, controllers map.

The API logs a labelled database-lifecycle block during step 2 and an integration-readiness block later. Read those before anything else — see the hub's [Operations and Troubleshooting](https://github.com/armoryworks/forge/wiki/Operations-and-Troubleshooting).

## Where to go next

| I want to… | Go to |
|---|---|
| Understand the projects and what belongs in each | **[[Project Layout]]** |
| Add an endpoint, entity or feature end to end | **[[Adding a Feature]]** |
| Run, filter or extend the test suites | **[[Testing]]** |
| Know the rules the build enforces, and why | **[[Conventions]]** |
| Get a stack running with hot reload | [Developer Setup](https://github.com/armoryworks/forge/wiki/Developer-Setup) (hub) |
| Consume this API from outside | [API Access](https://github.com/armoryworks/forge/wiki/API-Access) (hub) |
| Understand capability gating as a product mechanism | [Capability Gating](https://github.com/armoryworks/forge/wiki/Capability-Gating) (hub) |
| See how the whole stack fits together | [Architecture](https://github.com/armoryworks/forge/wiki/Architecture) (hub) |
| File an issue or a PR | [Contributing](https://github.com/armoryworks/forge/wiki/Contributing) (hub), then [`CONTRIBUTING.md`](https://github.com/armoryworks/forge-api/blob/main/CONTRIBUTING.md) here |

## A word on this repo's own docs

[`CLAUDE.md`](https://github.com/armoryworks/forge-api/blob/main/CLAUDE.md) at the root is the long-form working-agreement document for this repo, and it is the most detailed prose about backend patterns anywhere in the project. It is also **partly aspirational**: several rules it states as settled describe an intent the code has not converged on. An architecture test (`ClaudeMdFactsTests`) pins the handful of numbers in it to the code, but nothing pins the prose. Where this wiki and that file disagree, this wiki has been checked against the code — and the specific disagreements are named on [[Conventions]] rather than quietly smoothed over.
