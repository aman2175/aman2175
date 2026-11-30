# Hi, I'm Aman

I'm a developer based in Ontario, Canada. I build backend, data, and AI systems for field operations: the software behind the permits, fibre, and crews that get a network built and connected. I care about systems people can trust, where every number is traceable and every automated decision can be explained.

## ConstructionOps

ConstructionOps is the operations platform I designed and built for a large fibre-to-the-home build program. Before it, progress lived in GIS exports and separate spreadsheets. Today, project managers, contractors, and executives run the build from one system.

**Data platform.** A nightly pipeline collects GIS data, permit trackers, and field test results from a vendor API, cleans them, and loads them into PostgreSQL and PostGIS. The system records each milestone (ready, assigned, built, and spliced) on the day it first happens, and logs reversals instead of overwriting history. Daily snapshots at program, area, and network level show real pace and trends, not just today's totals.

**Modules.** Fibre build progress and dependencies, permit blockers by authority, contractor delivery and SLA tracking, splicing progress, scheduling against plan, and network testing. Weekly management and funder reports are generated automatically from the same data.

**AI assistant.** Users ask questions in plain English and get answers grounded in live data. I built it so its numbers can be trusted:
- it works through 18 domain-specific tools, not free-form database access
- it connects with a read-only role and can only query approved views
- a SQL whitelist blocks anything that isn't a safe read
- an answer guard checks every figure against the real data and flags anything unsupported
- a golden set of 23 hand-verified questions measures tool choice and answer accuracy

**Security and deployment.** Microsoft sign-in, with role-based access enforced on the server. I migrated the platform from AWS (EC2 and RDS) to on-prem Linux servers, using a multi-stage Docker build, a full database migration, a nightly data refresh, and nightly backups.

## FieldKit

[FieldKit](https://github.com/aman2175/FieldKit) is a dispatch system I'm building for field-service companies.

**The problem.** Dispatchers spend their day matching jobs to technicians by phone and spreadsheet. A wrong match means a second truck roll, a missed deadline means an SLA penalty, and two dispatchers can send two people to the same job.

**The approach.** When a job comes in, a scoring engine ranks technicians by skill, shift, distance, workload, parts on the van, and time left on the SLA. If every safety check passes, the job is assigned automatically. Anything uncertain goes to an exception queue with the top three candidates, and every decision comes with a clear breakdown of why.

**Built so far:
