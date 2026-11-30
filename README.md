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
- **Backend:** Python, FastAPI, Pydantic, SQLAlchemy, Alembic, REST APIs, JWT, pytest
- **Data:** SQL, PostgreSQL, PostGIS, pandas, ETL pipelines, Redis, QGIS
- **AI:** LLM tool calling, Ollama, golden-set evaluation, output validation, scikit-learn, MLflow
- **Frontend:** JavaScript, React, Vite, Tailwind CSS, Leaflet, AG Grid, Chart.js
- **Reporting:** Matplotlib, python-pptx, ReportLab
- **Infrastructure:** Docker, Docker Compose, Linux, Nginx, Git, GitHub Actions, AWS (EC2, RDS, S3)
- **Infrastructure:** Docker, Linux, Nginx, AWS, Azure, GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/amandeep-singh-0964621b1) · aman2175217@gmail.com
