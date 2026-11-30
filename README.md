# Amandeep Singh

**AI & Data Engineer** · Ottawa, Canada

I design and operate production backend, data, and AI systems for field operations: the platforms that coordinate permits, schedules, and crews on large infrastructure programs. My focus is systems people can trust, where every figure is traceable to its source and every automated decision can be explained.

## ConstructionOps

The operations platform I designed, built, and run in production for a large fibre-to-the-home program. Project managers, contractors, and executives manage the build from a single source of truth. Because milestone history is preserved rather than overwritten, teams can see exactly where work is stalling and clear blockers earlier.

- **Data platform:** a nightly pipeline ingests GIS data, permit trackers, and vendor API test results into PostgreSQL and PostGIS. Milestones are stamped when first reached, reversals are logged, and daily snapshots measure delivery pace over time.
- **Product:** build progress and dependencies, permit blockers, contractor delivery and SLA tracking, splicing, scheduling against plan, network testing, and automated executive reporting.
- **AI analyst:** answers plain-English questions from live data through 18 domain tools. It runs on a read-only role restricted to approved views, behind a SQL whitelist and an answer guard that rejects any figure the tools did not return. A golden set of 23 verified questions measures accuracy.
- **Security:** Microsoft sign-in with server-enforced role-based access, and a separate read-only database role for the AI layer.
- **Deployment:** CI/CD to AWS (EC2 and RDS) with GitHub Actions, then migrated production to on-prem Linux: multi-stage Docker build, separate app and database servers, a locked nightly reload that restores traffic only after a health check, and nightly backups.

## FieldKit

A multi-tenant dispatch engine for field-service companies, built independently. A scoring engine ranks technicians on skill, shift, distance, workload, parts on hand, and SLA time remaining. Jobs that pass every safety check are assigned automatically; the rest go to an exception queue with the top three candidates and the reasoning behind each.

**Implemented:** PostgreSQL row-level security with tenant isolation tests, the scoring and auto-assignment policy, a Redis lock that prevents double dispatch, Alembic migrations, and pytest coverage throughout.

ConstructionOps identifies where work is ready. FieldKit determines who should do it. Connecting the two is the next step.

## Skills

- **Backend:** Python, FastAPI, SQLAlchemy, Alembic, REST APIs
- **Data:** PostgreSQL, PostGIS, pandas, ETL pipelines, Redis
- **AI:** LLM tool calling, golden-set evaluation, output validation
- **Frontend:** React, Chart.js
- **Infrastructure:** Docker, Linux, Nginx, AWS, Azure, GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/amandeep-singh-0964621b1) · aman2175217@gmail.com
