# Hi, I'm Aman

I'm a software developer based in Ontario, Canada. In my current role I build backend, data, and AI systems for field operations: the software behind the permits, schedules, and crews that get large infrastructure built and connected. I care about systems people can trust, where every number is traceable and every automated decision can be explained.

## ConstructionOps

ConstructionOps is the operations platform I designed and built in my current role, for a large fibre-to-the-home build program. Project managers, contractors, and executives run the build from one system, on a single source of truth. Because milestone history is recorded rather than overwritten, teams see where the build is actually stalling and clear blockers earlier, so the program moves faster.

**Data platform.** A nightly pipeline collects GIS data, permit trackers, and field test results from a vendor API, cleans them, and loads them into PostgreSQL and PostGIS. The system records each milestone (ready, assigned, built, and spliced) on the day it first happens, and logs reversals instead of overwriting history. Daily snapshots at program, area, and network level show real pace and trends, not just today's totals.

**Modules.** Build progress and dependencies, permit blockers by authority, contractor delivery and SLA tracking, splicing progress, scheduling against plan, and network testing. Weekly management and funder reports are generated automatically from the same data.

**AI assistant.** Users ask questions in plain English and get answers grounded in live data. I built it so its numbers can be trusted:
- it works through 18 domain-specific tools, not free-form database access
- it connects with a read-only role and can only query approved views
- a SQL whitelist blocks anything that isn't a safe read
- an answer guard checks every figure against the real data and flags anything unsupported
- a golden set of 23 hand-verified questions measures tool choice and answer accuracy

**Security and deployment.** Microsoft sign-in, with role-based access enforced on the server. I migrated the platform from AWS (EC2 and RDS) to on-prem Linux servers, using a multi-stage Docker build, a full database migration, a nightly data refresh, and nightly backups.

## FieldKit

[FieldKit](https://github.com/aman2175/FieldKit) is a dispatch system I'm building in my own time, for field-service companies.

**The problem.** Dispatchers spend their day matching jobs to technicians by phone and spreadsheet. A wrong match means a second truck roll, a missed deadline means an SLA penalty, and two dispatchers can send two people to the same job.

**The approach.** When a job comes in, a scoring engine ranks technicians by skill, shift, distance, workload, parts on the van, and time left on the SLA. If every safety check passes, the job is assigned automatically. Anything uncertain goes to an exception queue with the top three candidates, and every decision comes with a clear breakdown of why.

**Built so far:**
- multi-tenant PostgreSQL with row-level security, proven by an isolation test
- the scoring engine and the auto-assign policy with an exception queue
- a Redis lock that prevents double dispatch
- schema managed with Alembic migrations, and tests at every step

**Next:** event streaming through a transactional outbox, SLA metrics computed in the data warehouse, an AI clerk that drafts jobs from emails but never assigns technicians, and deployment to Azure with infrastructure as code and CI.

## How they connect

The two projects solve two halves of the same problem. ConstructionOps knows where the network is ready to connect, and FieldKit decides who should go there. My goal is for ready locations to become FieldKit jobs automatically, and for completed work to flow back into ConstructionOps reporting.

## Skills

- **Backend:** Python, FastAPI, SQLAlchemy, Alembic, REST APIs
- **Data:** PostgreSQL, PostGIS, pandas, ETL pipelines, Redis
- **AI:** LLM tool calling, evaluation with golden sets, output validation
- **Frontend:** React, Chart.js
- **Infrastructure:** Docker, Linux, Nginx, AWS, Azure

## Currently

Working full time as a software developer on ConstructionOps, building FieldKit one tested piece at a time, and learning French.

## Contact

[LinkedIn](https://www.linkedin.com/in/amandeep-singh-0964621b1/) · aman2175217@gmail.com
