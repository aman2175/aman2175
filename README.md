# Amandeep Singh

**AI & Data Engineer** · Ottawa, Canada

I design and operate production backend, data, and AI systems for field operations. I build systems people can trust: every figure traceable to its source, every automated decision explainable.

## ConstructionOps

The production platform I designed and run for a large fibre-to-the-home program. Project managers, contractors, and executives manage the build from one system.

- **Data:** nightly pipeline from GIS, permit trackers, and a vendor API into PostgreSQL and PostGIS, with milestone history preserved and daily pace snapshots.
- **AI:** 18 domain tools on a read-only role, a SQL whitelist, an answer guard, and a 23-question evaluation set.
- **Security:** Microsoft sign-in with server-enforced role-based access.
- **Deployment:** GitHub Actions to AWS, then migrated to on-prem Linux with Docker, separate app and database servers, a locked nightly reload, and nightly backups.

## FieldKit

A multi-tenant dispatch engine I am building independently. It scores technicians on skill, shift, distance, workload, parts, and SLA time, auto-assigns the safe jobs, and sends the rest to an exception queue with the reason.

PostgreSQL row-level security with isolation tests, a Redis lock against double dispatch, Alembic migrations, and pytest.

## Skills

- **Backend:** Python, FastAPI, SQLAlchemy, Alembic, REST APIs
- **Data:** PostgreSQL, PostGIS, pandas, ETL pipelines, Redis
- **AI:** LLM tool calling, golden-set evaluation, output validation
- **Frontend:** React, Chart.js
- **Infrastructure:** Docker, Linux, Nginx, AWS, Azure, GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/amandeep-singh-0964621b1) · aman2175217@gmail.com
