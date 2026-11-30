# Hi, I'm Aman

Developer in Ontario, Canada, building backend, data, and AI systems for field operations:
the people, permits, and fibre that get a network built, and the crews that connect it.

## What I build

### ConstructionOps (work, private)
Operations platform for a large fibre-to-the-home build program. It replaced a set of
GIS exports and tracker spreadsheets with one system that project managers, contractors,
and executives use to plan and run the build.

**Data platform**
- Nightly ETL pipeline: GIS exports, permit trackers, and field ONT test results
  (pulled from a vendor API) cleaned and loaded into PostgreSQL and PostGIS
- Persistent milestone history: ready, assigned, built, and spliced dates stamped by the
  system the day each state is first seen, with reversals logged instead of overwritten
- Daily snapshots at program, subdivision, and OLT level for trend and pace reporting
- QGIS connected to the same PostGIS design, so maps and dashboards describe one network

**Modules**
- **Fibre build analysis:** trunk explorer, permit dependencies, homes unlocked per trunk
- **Permit analysis:** municipal, highway, railway, and water-crossing permits, with blockers by authority
- **Delivery analytics:** contractor throughput (km/week), SLA tracking, over-SLA work flagged
- **Splicing analytics:** splice closure and terminal lifecycle, contractor speed, weekly progress
- **Scheduling:** milestones and a monthly plan tracked against actuals and current pace
- **Network testing:** ONT test results and ready-to-activate homes
- **Reporting:** automated weekly PowerPoint and funder reports generated from the same data

**AI assistant, built to be trusted with numbers**
- Natural-language Q&A over the build data through 18 domain-specific tools
- Read-only database role and a curated semantic layer of views; base tables are never exposed
- Whitelist SQL validator: SELECT only, approved views only, row limits enforced
- Numeric answer guard: every figure in an answer is checked against the tool output,
  and unsupported numbers are flagged rather than shown as fact
- Evaluation: a golden set of 23 hand-verified questions scoring tool choice and answer
  facts separately, plus routing tests and a latency benchmark
- Runs on an OpenAI-compatible client, including a self-hosted model (Qwen via Ollama)

**Security**
- Microsoft (Azure AD) sign-in and JWT sessions
- Role-based access (owner, admin, PM, viewer) enforced on the server, not only in the UI

**Migration: AWS to on-prem**
- Moved production from AWS (EC2 with systemd and Nginx, plus RDS PostgreSQL) to two
  on-prem Ubuntu VMs: one for the application, one for the database
- Multi-stage Docker image: React built in a Node stage; only the build output is copied
  into a slim Python runtime that runs as a non-root user with a health check
- Database moved with a one-time `pg_dump` and restore from RDS, then verified table by table
- Nightly data refresh and nightly `pg_dump` backups on the database VM

### [FieldKit](https://github.com/aman2175/FieldKit) (personal, in progress)
Dispatch system for field-service companies. An inbound request becomes a job, a scoring
engine ranks technicians, safe jobs are auto-assigned, and everything else goes to a human.

**The business problem**
Dispatchers spend their day matching jobs to technicians by phone and spreadsheet.
Wrong matches cost a second truck roll, missed SLAs cost penalties, and two dispatchers
sometimes send two people to the same job. FieldKit is built to:
- **Cut dispatcher workload:** routine jobs are assigned by policy, and people only see the exceptions
- **Raise first-visit fix rate:** the technician with the right skill and the right part on the van ranks first
- **Protect SLAs:** jobs close to their deadline are weighted up before they breach
- **Prevent double dispatch:** a Redis lock makes assignment safe when two dispatchers act at once
- **Keep every decision explainable:** each score has a factor breakdown, and every manual confirmation is audited
- **Serve many companies from one deployment:** each company's data is isolated by the database itself

**Built so far**
- Multi-tenant PostgreSQL with row-level security, proven by an isolation test that
  connects as the app role and fails if one tenant can read another
- Schema managed with Alembic migrations: jobs, technicians, skills, shifts, customers,
  sites, trucks, parts, van stock, audit log, and outbox
- Scoring engine: skill, shift, distance, workload, parts on the van, SLA urgency
- Auto-assign policy: a job is assigned only when every check passes (known customer,
  site ready, clear score gap, part on van, not VIP, emergency, or duplicate); otherwise
  it goes to the exception queue with the top three candidates
- Assign service: Redis lock, then decide, then save, with the lock always released
- Tested with pytest at every step

**Next**
- Transactional outbox, with domain events published to Redpanda
- Dagster and dbt for SLA metrics and percent auto-assigned, computed in the warehouse
- An AI clerk that drafts jobs from email and reads metrics; it never assigns a technician
- Deployment to Azure with Terraform, Key Vault for secrets, and GitHub Actions CI
  that blocks a deploy on any failing test

### How the two connect
ConstructionOps knows **where the network is ready**: permits cleared, fibre built, splicing
done. FieldKit decides **who goes there**. The plan is for ready points to flow into FieldKit
as new-activation jobs, and for completion times to flow back into ConstructionOps reporting.

```mermaid
flowchart LR
  A[ConstructionOps<br/>build and readiness] -->|ready to connect| B[FieldKit<br/>new activation job]
  B --> C[Scoring and auto-assign]
  C --> D[Technician on site]
  D -->|completed, visit time| A
```

## Stack

**Backend and data:** Python · FastAPI · SQLAlchemy · Alembic · PostgreSQL · PostGIS · Redis · pandas
**Frontend:** React · Chart.js · Tailwind
**AI:** LLM tool calling · golden-set evaluation · output validation · Ollama
**Infrastructure:** Docker · Linux · Nginx · AWS (EC2, RDS) · Azure

## Currently

- Building FieldKit one tested slice at a time
- Learning French

## Contact

- LinkedIn: [amandeep-singh](https://www.linkedin.com/in/amandeep-singh-0964621b1/)
- Email: aman2175217@gmail.com
