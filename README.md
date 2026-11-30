# Hi, I'm Aman

Developer in Ontario, Canada, building backend, data, and AI systems for field operations:
the permits, fibre, and crews that get a network built and connected.

## ConstructionOps (work, private)
Operations platform for a large fibre-to-the-home build program. It replaced GIS exports
and tracker spreadsheets with one system for project managers, contractors, and executives.

- **Data pipeline:** nightly ETL from GIS, permit trackers, and a field-test vendor API into
  PostgreSQL/PostGIS, with system-stamped milestone dates (ready, assigned, built, spliced)
  and daily snapshots for trends
- **Modules:** fibre build analysis, permit blockers by authority, contractor delivery and
  SLA, splicing analytics, scheduling against plan, network testing, and automated weekly reports
- **AI assistant:** natural-language answers through 18 domain tools, a read-only database
  role, a SQL whitelist, a numeric answer guard that flags any figure not in the data, and a
  golden-set evaluation of 23 hand-verified questions
- **Security:** Microsoft sign-in with role-based access enforced on the server
- **Migration:** moved production from AWS (EC2, RDS) to on-prem Ubuntu VMs, using a
  multi-stage Docker image, a `pg_dump` and restore, and nightly backups

## [FieldKit](https://github.com/aman2175/FieldKit) (personal, in progress)
Dispatch system for field-service companies. A scoring engine ranks technicians,
safe jobs are auto-assigned, and only the exceptions reach a dispatcher.

**Why it matters:** less dispatcher time per job, the right technician with the right part
on the first visit, SLAs protected before they breach, and no two people sent to the same job.

- **Built:** multi-tenant PostgreSQL with row-level security and an isolation test, a scoring
  engine (skill, shift, distance, workload, parts on van, SLA), an auto-assign policy with an
  exception queue, a Redis assign lock, Alembic migrations, and pytest throughout
- **Next:** outbox events to Redpanda, dbt SLA metrics, an AI clerk that drafts jobs but never
  assigns them, and Azure deployment with Terraform and CI

**How they connect:** ConstructionOps knows where the network is ready to connect. FieldKit
turns those points into jobs and decides who goes there. Completion times flow back into reporting.

```mermaid
flowchart LR
  A[ConstructionOps<br/>ready to connect] --> B[FieldKit<br/>new activation job]
  B --> C[Scoring and auto-assign]
  C --> D[Technician on site]
  D -->|completed| A
```

## Stack
**Backend and data:** Python · FastAPI · SQLAlchemy · Alembic · PostgreSQL · PostGIS · Redis · pandas
**Frontend:** React · Chart.js
**AI:** tool calling · evaluation · output validation · Ollama
**Infrastructure:** Docker · Linux · Nginx · AWS · Azure

## Currently
Building FieldKit one tested slice at a time, and learning French.

## Contact
[LinkedIn](https://www.linkedin.com/in/amandeep-singh-0964621b1/) · aman2175217@gmail.com
