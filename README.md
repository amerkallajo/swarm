# SWARM · Website reviews and outreach drafts

**Which business should a design team approach first, and why?** I built SWARM to answer that
question from a reviewer’s observations. It ranks website issues, links each score to its evidence
and prepares Arabic and English drafts for human review. Drafts stay on the operator’s machine.

Amer Kallajo · TypeScript · PostgreSQL · PGlite

[Run the example](#run-the-example) · [Inspect the test](packages/pilot/test/pilot-pipeline.test.mjs) · [Review the database rules](packages/database/README.md)

![Synthetic pilot results. The three studios scored 84, 81 and 81. Four findings led to three drafts and zero contact attempts.](docs/pilot-results.svg)

## Why the first studio ranks higher

The [pipeline test](packages/pilot/test/pilot-pipeline.test.mjs) uses three fictional studios. Each
has a booking problem. Studio 1 also has incomplete package prices. Its second finding covers a
different category, adding three points to its website score. That puts it first in the review
queue at 84 out of 100. All three receive zero points for response likelihood because the test
provides no evidence that anyone will reply.

The first draft uses the pricing observation, which has higher reviewer confidence than the
booking observation. The test produces one Arabic draft and two English drafts. It also checks
the most important number in the report, **zero contact attempts**.

## How the pilot works

| Step             | What I built                                                                                                                                                     | Inspect                                                                                       |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Review sources   | Check a discovery run against its saved hashes before importing it. Replaying an unchanged import preserves the existing records.                                | [Discovery](packages/discovery/README.md)                                                     |
| Capture evidence | Import up to ten reviewed businesses per audit file. Each finding needs an observation, HTTPS source, business impact, recommendation, confidence and timestamp. | [Audit importer](packages/pilot/src/index.ts)                                                 |
| Rank and draft   | Link each score to its evidence. Select up to three eligible businesses and use the strongest finding for each local draft.                                      | [Scoring rules](docs/LEAD_SCORING.md) · [Pilot code](packages/pilot/src/index.ts)             |
| Control contact  | Bind approval to the exact draft and recipient. Only a human approver can approve outreach. Suppression takes precedence.                                        | [State transitions](packages/domain/src/index.ts) · [Database tests](packages/database/test/) |

**Project status.** This is a working TypeScript CLI with local PostgreSQL through PGlite. A person
reviews the websites and provides the audit findings. The dashboard and worker are placeholders.
The pilot has no delivery provider, live approval interface or preview publishing service.

## Run the example

Use Node.js 24 or newer. From the repository root, install the pinned dependencies, compile the
pilot and run its five tests.

```sh
npx --yes pnpm@11.9.0 install --frozen-lockfile
npx --yes pnpm@11.9.0 --filter @swarm/pilot compile-cli
npx --yes pnpm@11.9.0 --filter @swarm/pilot test
```

The tests use synthetic records and an in-memory database. They need no credentials or external
database. The final test checks the ranking, draft languages and absence of contact attempts.

## What the first source test taught us

The first source test covered independent vehicle detailing and ceramic-coating studios in Riyadh and Jeddah.
The [bounded OpenStreetMap run](packages/discovery/README.md) returned 736 records. Only one
candidate survived the initial filters and its listing had no website link. A missing link in a
directory tells us little about a business's website, so validation requires a reviewed import.

The [pilot plan](docs/FAST_TRACK_PILOT.md) targets up to 30 candidates, 15 validations, 10 audits,
five businesses for review and three drafts. Contacting even one business requires separate human
approval of the exact recipient, channel and message. These are pilot goals. The chart above uses
only the synthetic test.

## Development

[Monorepo layout](packages/) · [Architecture](docs/ARCHITECTURE.md) · [Database schema](docs/DATABASE_SCHEMA.md) · [CI checks](docs/BRANCH_PROTECTION.md) · [Backlog](BACKLOG.md)

The [configuration package](packages/config/) defaults `OUTREACH_ENABLED` and
`PREVIEW_PUBLISH_ENABLED` to false. Keep budgets at zero and all credentials out of version control.
Use separate local and production credentials and rotate anything exposed. Review
[security](docs/SECURITY.md) and [compliance](docs/COMPLIANCE.md) before considering any
integration. Any future delivery must have a durable approval record and an idempotency key.
Opt-outs and blacklists override workflow decisions. Changes to markets, sensitive professions,
pricing, timelines, previews or strategy require human review.

<details>
<summary>Run all checks and explore the CLI</summary>

The `check` command covers formatting, lint, type checks, tests and builds. The default discovery
command uses a synthetic fixture. It does not create the reviewed input needed for validation.

```sh
npx --yes pnpm@11.9.0 check
npx --yes pnpm@11.9.0 pilot:discover
```

For a separate reviewed run, follow the [manual import instructions](packages/discovery/README.md).
Keep all source material and output under the ignored `.var/pilot/` directory. After importing a
sufficient reviewed cohort and preparing an audit file, run the [pilot commands](packages/pilot/README.md).

```sh
npx --yes pnpm@11.9.0 pilot:validate
npx --yes pnpm@11.9.0 pilot:audit -- --manual .var/pilot/audit/import/reviewed-audits.json
npx --yes pnpm@11.9.0 pilot:score
npx --yes pnpm@11.9.0 pilot:draft
npx --yes pnpm@11.9.0 pilot:report
```

For the wider plan, see [integrations](docs/INTEGRATIONS.md), [outreach](docs/OUTREACH_WORKFLOW.md),
[preview generation](docs/PREVIEW_GENERATION.md), [costs](docs/COST_MODEL.md),
[the pilot milestone](https://github.com/amerkallajo/swarm/issues/26) and
[the discovery milestone](https://github.com/amerkallajo/swarm/issues/31).

</details>
