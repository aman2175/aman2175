# Hi, I'm Aman

Developer in Ontario, Canada, building backend and data systems for field operations:
the people, permits, and fibre that get a network built.

## What I build

**ConstructioOps** (work, private)
Live dashboard for a large fibre-to-the-home build program. It turns GIS and
tracker spreadsheets into one picture: fibre built, permits cleared, homes passed,
splicing progress, and contractor speed against SLA.
- Nightly ETL from Excel and field-test data into PostgreSQL
- Persistent milestone dates (ready, assigned, built) for pace and SLA tracking
- FastAPI backend with role-based access and Microsoft sign-in
- React and Chart.js analytics, deployed with Docker

**[FieldKit](https://github.com/aman2175/FieldKit)** (personal, in progress)
A dispatch system for field-service companies. A scoring engine ranks technicians
for each job, safe jobs are auto-assigned, and everything else goes to a human.
- Multi-tenant PostgreSQL with row-level security and an isolation test
- Scoring engine: skill, shift, distance, load, parts on the van, SLA
- Redis lock so two dispatchers can't take the same job
- Alembic migrations, pytest at every step
- Next: outbox events, dbt SLA metrics, an AI clerk with a fixed set of tools

## Stack

Python · FastAPI · SQLAlchemy · PostgreSQL · Redis · pandas · React · Docker · Azure

## Currently

- Building FieldKit one tested slice at a time
- Learning French

## Contact

- LinkedIn: <https://www.linkedin.com/in/amandeep-singh-0964621b1/L>
- Email: <aman2175217@gmail.coml>
