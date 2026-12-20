### Hi, I'm Niket

I'm a software engineer at **Tata Consultancy Services (TCS)**, and I work with Python, SQL, PySpark
and C++. Outside work I build backend systems: REST APIs, background job processing, and the
databases behind them. I'm looking for SDE-1 roles in backend engineering and distributed systems.

#### Featured projects

**[crewcall](https://github.com/Niket455/crewcall)**: a live operations app for event crews.
Planners split an event into tasks and assign them, and helpers update them from their phones.
Changes reach every screen through Postgres LISTEN/NOTIFY and WebSockets, and reminders are sent
exactly once.
FastAPI · PostgreSQL · SQLAlchemy · Next.js · TypeScript · Playwright ·
[live demo](https://crewcall-omega.vercel.app/login)

**[careerpilot](https://github.com/Niket455/careerpilot)**: a job-search platform API. It collects
jobs from ATS sources (Greenhouse, Lever, Ashby, SmartRecruiters), removes duplicates, scores
matches with an explanation for each score, and keeps an event-sourced record of every
application. Scheduled work runs on Celery.
FastAPI · PostgreSQL · Celery · Redis · Docker

**[document-processing-pipeline](https://github.com/Niket455/document-processing-pipeline)**:
an asynchronous document ingestion service. Uploads return 202, and ARQ workers extract, clean
and chunk the text. Workers claim jobs atomically, retry transient failures with backoff, and
recover jobs that got stuck.
FastAPI · ARQ · Redis · SQLAlchemy · Alembic · Docker

#### Skills

- **Languages:** Python, C++, SQL
- **Backend:** FastAPI, REST API design, SQLAlchemy, Alembic, JWT authentication, background workers (ARQ, Celery)
- **Data:** PostgreSQL, Redis, PySpark
- **Tooling:** Git, GitHub Actions, Docker, pytest, Ruff, mypy
