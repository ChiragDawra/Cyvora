# Cyvora

A live, self-hostable open-source-threat-intel aggregation and anomaly-flagging dashboard. Ingests free OSINT feeds (abuse.ch URLhaus/Feodo Tracker, CISA KEV, AlienVault OTX, AbuseIPDB), normalizes them into a common IOC schema, and visualizes them on a globe/2D map — built primarily as a cloud/DevOps engineering showcase, with statistical anomaly detection as an honestly-scoped secondary layer.

**Start here:** [`EXECUTION_GUIDE.md`](./EXECUTION_GUIDE.md) — the live, checkbox-tracked build plan. It reconciles the two research docs below into one source of truth; where they conflict, the guide wins.

- [`GPT_Analysis.md`](./GPT_Analysis.md) — original broad system-design research (reference only)
- [`Claude_Analysis.md`](./Claude_Analysis.md) — feasibility critique and the staged MVP plan the guide is built from

## Live

**https://d2w3ir83bk8ei4.cloudfront.net**

| Globe view | 2D map view |
|---|---|
| ![Globe view](./docs/images/globe-view.jpg) | ![2D map view](./docs/images/map-view.jpg) |

Plotted points are real, geo-tagged malicious IPs pulled live from URLhaus/Feodo and
enriched via AbuseIPDB. The API's `?geo=true` param pages backward through the
type-time GSI (see `backend/api/handler.py`) to always return geo-tagged IOCs, since the
daily enrichment job (capped at 400 IPs/day) runs behind ingestion volume and the newest
IOCs rarely have `geo` yet.

## Architecture

```
EventBridge Scheduler                     ┌──────────────┐
  ├─ hourly ──▶ urlhaus  Lambda ──┐       │   Browser    │
  ├─ hourly ──▶ feodo    Lambda ──┤       └──────┬───────┘
  ├─ daily  ──▶ cisa_kev Lambda ──┤              │ HTTPS
  └─ daily  ──▶ otx      Lambda ──┤              │
                                  ▼              ▼
                        ┌──────────────┐  ┌──────────────┐
                        │  S3 landing  │  │  CloudFront  │
                        │  (raw JSON,  │  └──────┬───────┘
                        │   7-day TTL) │         │
                        └──────┬───────┘   ┌─────┴──────┐
                    s3:ObjectCreated       │ S3 frontend│
                               ▼           │  (private, │
                        ┌──────────────┐   │    OAC)    │
                        │  normalizer  │   └────────────┘
                        │    Lambda    │
                        └──────┬───────┘   ┌──────────────┐
                               ▼           │ API Gateway  │
                        ┌──────────────┐   │  (HTTP API)  │
                        │   DynamoDB   │◀──┴──────┬───────┘
                        │  cyvora-iocs │          │
                        │  + GSI, TTL  │   ┌──────┴───────┐
                        └──────▲───────┘   │  api Lambda  │
                               │           └──────────────┘
                        ┌──────┴────────┐
   daily ──────────────▶│ abuseipdb     │  confidence score
                        │ enrich Lambda │  + country geo
                        └───────────────┘

  normalizer also writes per-type daily counts to S3, which the detector reads:

                        ┌─────────────────┐
                        │ S3 _state/      │
                        │ anomaly_counts  │
                        └────────┬────────┘
                                 ▼
   daily ──────────────▶┌─────────────────┐───▶ SNS alerts topic ──▶ email
                        │ anomaly_detector│
                        │ Lambda (z > 3)  │───▶ DynamoDB cyvora-alerts
                        └─────────────────┘         │  (on-demand, 30-day TTL)
                                                    ▼
                                              GET /alerts ──▶ Browser
```

Every arrow is Terraform-managed. CI (`terraform validate` + tests) runs on every push;
`deploy.yml` applies the stack and publishes the frontend on main, authenticating through
GitHub OIDC rather than stored AWS keys.

**Data flow.** Each feed Lambda pulls its source and lands the raw JSON in S3, skipping the
write entirely when the payload hasn't changed since the last pull. The object landing
triggers the normalizer, which maps each feed's format into one common IOC schema and
writes only records newer than that feed's watermark. A daily Lambda enriches a capped
subset of IP IOCs through AbuseIPDB, adding a confidence score and country-level geo. The
API Lambda serves recent IOCs out of a GSI, and the statically-exported Next.js app plots
the ones that have geo.

**Anomaly detection.** The normalizer also records how many IOCs of each type it wrote,
appending to a rolling 30-day series in S3 — not DynamoDB, since `cyvora-iocs` has no
spare capacity (see *Cost design*). A daily Lambda reads that series and, for any type
with at least 7 days of baseline, flags today's count when its z-score exceeds 3. Flagged
spikes are published to SNS and recorded in `cyvora-alerts`, which the frontend reads
through `GET /alerts`. This is deliberately statistical, not predictive: it says *this
volume is unusual against its own history*, and nothing about what happens next.

## Cost design

The whole thing is built to run at effectively **$0/month**, and that constraint drove real
architectural decisions rather than being an afterthought:

- **DynamoDB is provisioned, not on-demand.** The always-free 25 WCU / 25 RCU applies only
  to provisioned capacity — on-demand has no free allowance at all. The one exception is
  `cyvora-alerts`: that free pool is account-wide rather than per-table and `cyvora-iocs`
  already holds nearly all of it, so a handful of alert rows a day go on-demand, where
  they round to fractions of a cent.
- **Feeds are watermarked.** URLhaus re-serves the same ~550 URLs on every poll; writing
  all of them every time was a ~$12/month line item on its own.
- **Everything expires.** 90-day TTL on IOCs, 7-day expiry on raw pulls, 7-day log
  retention — no unbounded growth anywhere.
- **A $5/month Budgets alarm** is the backstop, plus a CloudWatch alarm on DynamoDB
  throttling as the early signal that the pipeline is outgrowing the free tier.

`PHASE1_ISSUES.md` has the full audit, including the numbers behind each decision.

## Repo structure

```
infra/        Terraform (all AWS resources) — see infra/README.md for setup
ingestion/    Feed pullers, normalizer, enrichment and anomaly detector (Python)
backend/      API Lambda behind API Gateway (Python)
frontend/     Next.js app, static export (globe, 2D map, and DBSCAN cluster views)
scripts/      Frontend publish helper and the deploy-variable CI guard
docs/images/  Screenshots used above
```

## Running it yourself

Full setup is in [`infra/README.md`](./infra/README.md). The short version: copy
`.env.example` to `.env` and fill in the AWS credentials and three feed API keys, copy
`infra/terraform.tfvars.example` to `terraform.tfvars`, then:

```bash
./infra/bootstrap.sh          # one-time, creates the Terraform state bucket
./ingestion/build_layer.sh    # lambda.tf reads the directory this produces
cd infra && ./run.sh apply
../scripts/deploy_frontend.sh
```

Pushing to `main` does the same thing through GitHub Actions, via OIDC rather than stored
AWS keys.

The tests need no AWS account and hit no live feeds:

```bash
# one venv covers both Python suites - requirements-dev.txt is a superset of the
# backend's single dependency
python3 -m venv ingestion/.venv
./ingestion/.venv/bin/pip install -r ingestion/requirements-dev.txt

(cd ingestion && ../ingestion/.venv/bin/python -m pytest -q)   # 68
(cd backend   && ../ingestion/.venv/bin/python -m pytest -q)   # 22
(cd frontend  && npm ci && npm test)                           # 21
```

## Status

**v1 and v2 are both fully deployed and live.** Every resource is Terraform-managed:
four feeds on schedule, the S3 to normalizer to DynamoDB pipeline, AbuseIPDB enrichment,
the API, both buckets, and CloudFront serving the frontend at the URL above. The pipeline
has been observed running continuously; `cyvora-iocs` holds 24,122 IOCs as of
2026-08-23.

v2 added the statistical anomaly detector, SNS spike alerts backed by the `cyvora-alerts`
table and `GET /alerts`, the client-side DBSCAN Clusters view, and the AlienVault OTX
feed. The detector reports zero anomalies so far, which is correct rather than broken —
it needs 7 days of baseline before it will flag anything.

Running the OTX feed yourself needs a free OTX API key in `.env` as `OTX_API_KEY`, plus
at least one subscribed pulse: `/pulses/subscribed` returns only what the account
follows, so an unsubscribed account lands an empty payload without erroring.

### Known operational characteristics

- **OTX is a recency window, not a mirror.** Each pull is capped at `PAGE_SIZE *
  MAX_PAGES` pulses, and OTX returns most-recently-modified first, so the oldest
  subscribed pulses fall off the end.
- **OTX's first request of the day is slow.** That endpoint is served from a cache a cold
  request has to populate: measured at 34.3s, then 2.8s, then 0.6s for an identical
  response. The puller retries, on the useful theory that the request which timed out is
  the one that warmed the cache.
- **Only IP IOCs get geo,** and only via the daily AbuseIPDB job capped at 400/day, so
  new IOCs take a while to become plottable. This is why the map query asks for
  `?geo=true` instead of simply taking the newest records.

See `EXECUTION_GUIDE.md` for the full checklist and `PHASE1_ISSUES.md` for the cost audit
and verification commands.
