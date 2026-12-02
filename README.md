# dataset-registry

[![ci](https://github.com/technobasant/dataset-registry/actions/workflows/ci.yml/badge.svg)](https://github.com/technobasant/dataset-registry/actions/workflows/ci.yml)
[![licence](https://img.shields.io/badge/licence-Apache--2.0-blue)](LICENSE)
![go](https://img.shields.io/badge/go-1.27-blue)

**Ownership before consumption.** A data-ownership control plane: every dataset has an
owning team and a person, a freshness SLO, a versioned contract, lineage from OpenLineage,
and a list of the teams that depend on it. A breaking change to the contract does not get
blocked and does not get shipped quietly; it waits until every one of those teams has
acknowledged it.

The data belongs to Lumen & Loom, an online homewares retailer — a standard e-commerce
scenario shared with [governed-agent](https://github.com/technobasant/governed-agent),
[streaming-platform](https://github.com/technobasant/streaming-platform) and
[realtime-ml](https://github.com/technobasant/realtime-ml): orders and payments on Kafka,
landed in Iceberg by Spark, modelled by dbt, a few loads in Airflow, and a feature pipeline
for the ML team.

Three rules carry the design:

1. **Nobody can depend on a dataset that nobody owns.** Datasets that appear only in lineage
   are recorded as unowned; registering as a consumer of one is refused until a team claims
   it.
2. **A breaking change is a conversation, not an incident.** The checker says what changed
   and which direction it breaks. Compatible changes publish; breaking ones open a change
   request that each registered consumer acknowledges or rejects with a reason. The owner
   publishes only when all have acknowledged.
3. **Freshness is a promise with a clock.** Staleness is measured from the last successful
   run that wrote the dataset, as OpenLineage reported it, and a breach is a recorded
   transition and a Prometheus alert.

![Datasets by freshness: the breached one and the one at risk first, and the four that nobody owns](docs/screenshots/datasets.png)

## What the measurements say

On one host (Apple M5; PostgreSQL 18 in a container; method, environment and every run in
[MEASUREMENTS.md](MEASUREMENTS.md)):

| Question | Measured |
|---|---|
| Does the checker ever call a breaking change safe? | **No**: 0 false negatives on 51 hand-labelled changes in BACKWARD, FORWARD and FULL. The labels are confirmed by an oracle that ran 8,092 probe documents through a real validator |
| How often does it cry wolf? | 2 of 51 per direction (96.1% accuracy): regex containment, `anyOf` and `multipleOf` are flagged as breaking both ways by design |
| How fast is OpenLineage ingest? | 1,221 events/s from one client at p50 0.72 ms; 8,782 events/s from 32 clients at p50 3.1 ms, p95 6.8 ms; 0 errors in 180,000 events |
| How fast are lineage queries? | Under 2.5 ms p50 for five hops in a 10,000-dataset graph; one hop costs the same at 100 and 10,000 datasets. Latency follows the neighbourhood (up to 1,817 nodes), not the graph |
| How late is a breach noticed? | Half the evaluator interval at the median, one interval at worst: 7.5 s p50 and 14.9 s max at the 15 s default |
| What is slow? | Listing all 1,000 datasets: 12.9 ms p50 (correlated subqueries per row). A mass status change across 10,000 SLOs: 3.1 s, one transaction per transition |
| Is the UI usable? | Lighthouse 99–100 on every category, desktop and mobile; automated audits only, no screen-reader testing |

## Quick start

```bash
git clone https://github.com/technobasant/dataset-registry && cd dataset-registry
make up        # PostgreSQL 18, API :8088, UI :3088, Prometheus :9098
make seed      # Lumen & Loom: 10 owned datasets, 8 dependencies, 6 h of Airflow/dbt/Spark runs
make demo      # unowned datasets, a breaking change acknowledged and published, lineage, SLOs
open http://localhost:3088
```

`make follow` keeps the healthy pipelines running; the inventory snapshot stays broken.
`make clean` removes everything, data included. Ports are overridable (`DR_API_PORT`,
`DR_WEB_PORT`, `DR_PG_PORT`, `DR_PROM_PORT`).

A pipeline reports lineage the way the OpenLineage HTTP transport does:

```bash
TOKEN=$(curl -s localhost:8088/api/v1/dev/tokens -d '{"subject":"airflow","role":"owner","team":"checkout"}' | jq -r .token)
curl -s localhost:8088/api/v1/lineage -H "Authorization: Bearer $TOKEN" -d @- <<'JSON'
{"eventType":"COMPLETE","eventTime":"2026-10-14T09:00:00Z","producer":"https://example.com/airflow",
 "schemaURL":"https://openlineage.io/spec/2-0-2/OpenLineage.json#/$defs/RunEvent",
 "run":{"runId":"7f1b8d2e-3c4a-4f5b-9a6c-1d2e3f4a5b6c"},"job":{"namespace":"airflow","name":"load_returns"},
 "inputs":[{"namespace":"iceberg://lake","name":"raw.orders"}],"outputs":[{"namespace":"iceberg://lake","name":"sales.returns"}]}
JSON
```

## Architecture

```mermaid
flowchart LR
  subgraph producers[Pipelines]
    af[Airflow]
    dbt[dbt]
    sp[Spark]
  end
  producers -->|OpenLineage RunEvent| ingest
  subgraph api[Go API · one binary]
    ingest[lineage ingest<br/>validated against 2-0-2]
    rules[registry rules<br/>ownership · consumers · contracts]
    checker[compatibility checker<br/>BACKWARD / FORWARD / FULL]
    cr[change-request<br/>state machine]
    eval[freshness evaluator<br/>every 15 s]
  end
  people([owners · consumers · admins]) --> web[Next.js UI<br/>server actions] -->|bearer token| rules
  rules --> checker --> cr
  ingest & rules & cr & eval --> pg[(PostgreSQL 18<br/>datasets · schema versions · consumers<br/>change requests · reviews · jobs · edges<br/>SLO transitions · append-only audit log)]
  eval -->|/metrics| prom[Prometheus<br/>breach alert]
  api -. OTLP traces .-> otel[(OTLP collector, optional)]
```

| Path | What it is |
|---|---|
| `api/internal/compat` | the checker, its 51 labelled cases and the probe oracle |
| `api/internal/registry` | ownership, consumers, contracts, change requests, audit |
| `api/internal/changereq` | the change-request state machine, nothing else |
| `api/internal/lineage` | OpenLineage validation, ingest, N-hop graph queries |
| `api/internal/freshness` | the SLO evaluator and its metrics |
| `api/internal/auth` | signed role tokens and the development issuer |
| `api/queries`, `api/migrations` | SQL compiled by sqlc; goose migrations embedded in the binary |
| `api/openapi/openapi.yaml` | OpenAPI 3.1, served at `/openapi.yaml` |
| `api/cmd/drbench` | seed, demo walkthrough and every benchmark |
| `web` | the UI and its Playwright tests |
| `docs/adr` | the decisions below, one page each |

## A breaking change

```mermaid
stateDiagram-v2
  [*] --> open: owner proposes a breaking version
  [*] --> approved: nobody depends on it
  open --> approved: last consumer acknowledges
  open --> rejected: a consumer rejects, with a reason
  open --> withdrawn: owner withdraws
  approved --> published: owner publishes
  approved --> withdrawn: owner withdraws
  published --> [*]
  rejected --> [*]
  withdrawn --> [*]
```

![A change request waiting on growth: finance has acknowledged, and the checker explains why integer → number breaks consumers](docs/screenshots/change-request.png)

What the report says for each change is the part people read:

| Change | Breaks BACKWARD? | Breaks FORWARD? | Under the default (FORWARD) |
|---|---|---|---|
| optional → required | yes: history without it fails | no | safe |
| required → optional | no | yes: consumers can find it missing | breaking |
| integer → number | no | yes: consumers expecting integers get 12.5 | breaking |
| enum value added | no | yes: an unknown value reaches consumers | breaking |
| enum value removed | yes | no | safe |
| optional field added (open object) | yes, strictly: old documents may hold that name with another type | no | safe |
| optional field removed (open object) | no | yes: the name is now unconstrained | breaking |

Each consumer that rejects must say why. An admin cannot acknowledge on a team's behalf.
A team that no longer depends on the dataset can unregister, which drops its pending review.

<p>
<img src="docs/screenshots/lineage.png" alt="Lineage two hops each way from marts.daily_revenue: an unowned FX table upstream, an unowned extract downstream" width="49%">
<img src="docs/screenshots/schema-diff.png" alt="A compatible change to raw.orders: an optional field added, safe under FORWARD" width="49%">
</p>

## Decisions

| Decision | Instead of | Why | ADR |
|---|---|---|---|
| Go, one binary, sqlc over hand-written SQL | Python with an ORM | The SQL that matters (row locks, a partial unique index, a recursive lineage walk) is the SQL that runs, typed at compile time and checked current in CI; low per-event cost on the ingest path | [0001](docs/adr/0001-go-and-sqlc.md) |
| OpenLineage RunEvents, validated against the published schema | A custom lineage format and adapters | Airflow, dbt, Spark and Flink already emit it; unowned datasets fall out for free | [0002](docs/adr/0002-openlineage-not-custom-lineage.md) |
| JSON Schema, compatibility defined on validity sets, FORWARD by default | Avro resolution rules | The contracts describe Iceberg tables and JSON topics; one rule (absent fields take `additionalProperties`) replaces a table of special cases; FORWARD is the direction that protects consumers | [0003](docs/adr/0003-json-schema-validity-sets.md) |
| Breaking changes wait for every consumer's acknowledgement | Rejecting every breaking change | Blocking pushes teams to `_v2` tables and contracts that describe nothing; asking the people affected keeps the contract true | [0004](docs/adr/0004-acknowledgement-not-block.md) |
| Freshness from the last successful OpenLineage write, on an interval | Querying the data, or event-driven timers | No access to the data needed; the lag is bounded and measured | [0005](docs/adr/0005-freshness-from-last-successful-write.md) |
| HS256 role tokens, open reads, a development issuer | Building an identity provider | Makes the authorization rules real and testable; swapping in OIDC touches one package | [0006](docs/adr/0006-tokens-and-open-reads.md) |

## Quality gates

| Gate | Command | In CI |
|---|---|---|
| gofmt, `go vet`, golangci-lint v2.14.0 | `make lint-go` | yes |
| sqlc output is current | `make sqlc-check` | yes |
| OpenAPI 3.1 lint (Redocly 2.63.0) | `make openapi-lint` | yes |
| `go test -race`: unit tests, integration against PostgreSQL 18, coverage reported (73.6% of `internal/`) | `make test-go`, `make cover` | yes |
| ESLint, `tsc --noEmit`, `next build` | `make web-check` | yes |
| Playwright: register → consume → breaking change → acknowledge → publish; an SLO breach shows | `make e2e` | yes |
| `make up seed demo` on a clean runner, breach visible in `/metrics` | — | yes |

## Limits

- **Authentication is a development issuer.** Anyone who can reach `/api/v1/dev/tokens` when
  it is enabled can mint any role. Tokens are HS256 with one shared key. Reads are open.
- **Freshness means a pipeline said `COMPLETE`.** A job that writes nothing and reports
  success keeps its dataset fresh. The registry trusts producers' clocks.
- **The checker is structural.** `$ref`, `anyOf`/`oneOf`, `patternProperties`, `multipleOf`
  and changed regular expressions are treated as breaking both ways. A real corpus with
  heavy `$ref` use would see many false alarms. Avro and Protobuf contracts are not
  supported.
- **The labelled set was written by the same person as the checker.** It tests the rules the
  checker claims; it is not a sample of real-world schema changes.
- **A consumer that never answers blocks the owner.** There is no expiry or escalation.
  Consumers registered after a change request opened are not asked about it.
- **Lineage only grows.** Edges are never retired; `last_seen` is recorded but unused.
  Facets — including the output schema, which could be checked against the contract — are
  ignored.
- **One host.** Every figure in MEASUREMENTS.md is from one machine with PostgreSQL in a
  container; there is no network latency in them, and other projects' containers were
  running.
- **The audit log** resists the application, not a database superuser, who can drop the
  trigger.

## Use this in your system

### The problem

Three rules carry the design: nobody can depend on a dataset that nobody owns; a breaking change is a conversation, not an incident; and freshness is a promise with a clock.

### What to copy

| File | What it does | What to change for your system |
|---|---|---|
| [`api/internal/compat/compat.go`](api/internal/compat/compat.go), [`oracle.go`](api/internal/compat/oracle.go), [`validate.go`](api/internal/compat/validate.go) | Compares two JSON Schema contracts on validity sets, reports each change with a BACKWARD and a FORWARD verdict, and calls keywords it cannot reason about breaking both ways. The oracle validates generated probe documents with a real validator | The default mode, which is set where a dataset is registered ([`api/internal/registry/service.go:156`](api/internal/registry/service.go#L156)), not in the checker. The contract language, if it is not JSON Schema (Avro and Protobuf are not supported). Requires `github.com/santhosh-tekuri/jsonschema/v6` (`oracle.go` and `validate.go` import it) |
| [`api/internal/compat/cases.json`](api/internal/compat/cases.json), [`cases.go`](api/internal/compat/cases.go), [`compat_test.go`](api/internal/compat/compat_test.go) | 51 hand-labelled changes (`cases.go` embeds `cases.json` with `go:embed` and exposes `LabelledCases`, which `compat_test.go` needs); the test fails on a label the oracle disagrees with, on any false negative, and on an over-report not marked `known_conservative` | Add the changes your teams make, with a `backward` and a `forward` label of `breaking` or `safe` |
| [`api/internal/changereq/changereq.go`](api/internal/changereq/changereq.go) | The change-request state machine: open, approved, published, rejected, withdrawn; a request with no consumers to ask starts approved | Nothing in the states; wire the events to your own review flow |
| [`api/migrations/00001_init.sql`](api/migrations/00001_init.sql) | Datasets, schema versions, consumers, change requests and reviews, jobs, lineage edges, SLO transitions; a partial unique index allowing one open or approved request per dataset; an append-only `audit_log` guarded by triggers | Names, and the team and owner columns |
| [`api/internal/lineage/lineage.go`](api/internal/lineage/lineage.go), [`spec/`](api/internal/lineage/spec) | Validates an OpenLineage RunEvent against the 2-0-2 schema, records edges and the last write, answers N-hop queries | The producer URIs your pipelines send. They are parsed, not enforced: `producer` is a required string, its `uri` format is not asserted, and nothing filters on it |
| [`api/internal/freshness/freshness.go`](api/internal/freshness/freshness.go) | `Classify`: healthy up to 75% of the SLO, `at_risk` above that, `breached` above the SLO; an interval evaluator that records each change | The at-risk ratio and the interval |
| [`deploy/rules.yml`](deploy/rules.yml), [`deploy/prometheus.yml`](deploy/prometheus.yml) | `DatasetFreshnessSLOBreached` (page) and `DatasetFreshnessAtRisk` (ticket, after 5 m) over `registry_dataset_slo_status` | Severities, the `for:` duration, the scrape target |
| [`api/openapi/openapi.yaml`](api/openapi/openapi.yaml), [`redocly.yaml`](redocly.yaml) | OpenAPI 3.1 for the API, including `POST /api/v1/datasets/{id}/compatibility-check`, "What proposing this schema would do, without storing it" | Servers and the auth scheme |
| [`docs/adr/`](docs/adr) | Six decision records with context, decision and consequences | Replace the context with yours; keep the structure |

### Checks to run against your own system

The checker's test runs every pair you add to `cases.json` through the oracle and the checker, so a label you got wrong or a change the checker would pass as safe fails the run. `make test-go` is the repository's command; the checker alone is `./internal/compat`, and the integration tests in the other packages need Docker:

```bash
cd api && go test -race -count=1 ./...
```

### Decisions to carry over

* **Define compatibility on validity sets, default to FORWARD, and never let a breaking change pass as safe.** "0 false negatives on 51 hand-labelled changes in BACKWARD, FORWARD and FULL", with labels confirmed by "an oracle that ran 8,092 probe documents through a real validator"; the price is "2 of 51 per direction (96.1% accuracy)". Measured in [MEASUREMENTS.md, section 5](MEASUREMENTS.md#5-compatibility-checker-accuracy) and the README's [measurements table](#what-the-measurements-say); decision in [ADR 3](docs/adr/0003-json-schema-validity-sets.md).
* **Ask the people a breaking change affects instead of rejecting it.** "Blocking pushes teams to `_v2` tables and contracts that describe nothing; asking the people affected keeps the contract true". A change with no registered consumers starts `approved`, and an admin cannot acknowledge for a team. Decision in [ADR 4](docs/adr/0004-acknowledgement-not-block.md), table in the README's [Decisions](#decisions).
* **Measure staleness from the last successful write, on an interval.** "7.5 s p50 and 14.9 s max at the 15 s default"; "The default interval (15 s) therefore adds up to 15 s on top of whatever SLO an owner sets". Measured in [MEASUREMENTS.md, section 4](MEASUREMENTS.md#4-freshness-breach-detection-delay), decision in [ADR 5](docs/adr/0005-freshness-from-last-successful-write.md).
* **Take lineage from OpenLineage instead of a custom format.** "Airflow, dbt, Spark and Flink already emit it; unowned datasets fall out for free". Ingest held "8,782 events/s from 32 clients at p50 3.1 ms, p95 6.8 ms; 0 errors in 180,000 events". Measured in [MEASUREMENTS.md, section 1](MEASUREMENTS.md#1-openlineage-ingest), decision in [ADR 2](docs/adr/0002-openlineage-not-custom-lineage.md).
* **Evaluate every SLO on a fixed tick, and know where it stops scaling.** "A mass status change across 10,000 SLOs: 3.1 s, one transaction per transition", and "That is the first thing to batch if the registry grows." Measured in [MEASUREMENTS.md, section 4](MEASUREMENTS.md#4-freshness-breach-detection-delay), README [measurements table](#what-the-measurements-say).

### What this does not cover

From [Limits](#limits):

* Authentication is a development issuer: anyone who can reach `/api/v1/dev/tokens` when it is enabled can mint any role, tokens are HS256 with one shared key, and reads are open.
* Freshness means a pipeline said `COMPLETE`. A job that writes nothing and reports success keeps its dataset fresh, and the registry trusts producers' clocks.
* The checker is structural. `$ref`, `anyOf`/`oneOf`, `patternProperties`, `multipleOf` and changed regular expressions are treated as breaking both ways, and a real corpus with heavy `$ref` use would see many false alarms.
* The labelled set was written by the same person as the checker; it is not a sample of real-world schema changes.
* A consumer that never answers blocks the owner: there is no expiry or escalation, and consumers registered after a change request opened are not asked about it.
* Lineage only grows, facets are ignored, and every figure comes from one host with no network latency. The audit log resists the application, not a database superuser.

## Roadmap

- OIDC token verification with group-to-role mapping; separate pipeline credentials.
- Check each run's OpenLineage schema facet against the published contract and record drift.
- Change-request expiry and escalation; notify consumers (webhook, chat) when one opens.
- Batch SLO transitions; keyset pagination and stored counts for the dataset list.
- Retire lineage edges not seen for N days; column-level lineage from the facet.
- Hash-chained audit log.
- Avro and Protobuf contracts behind the same report.

## Licence

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). The OpenLineage 2-0-2 JSON Schema
in `api/internal/lineage/spec` is the OpenLineage project's, also Apache-2.0.
