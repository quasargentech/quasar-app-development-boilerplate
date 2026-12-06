# Quasar App Development Boilerplate

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-starter-009688?logo=fastapi&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-2ea44f)

> **Quasar Gen Tech learning project.** This repository is a portfolio-ready educational starter, not a production service. Use synthetic or public sample data only.

## Purpose

A practical web application starter for API design, frontend integration, authorization, and deployment readiness.

**Service area:** Software and App Development  
**Career tracks:** Full Stack Developer · Backend Developer · Frontend Developer

## What you will build

- REST API and OpenAPI docs
- User and role model (demo only)
- Input validation and audit event example
- Frontend API client
- Environment-based configuration

## Technology

- React
- FastAPI
- PostgreSQL
- Docker
- GitHub Actions

## Quick start

Requirements: Docker Desktop or Docker Engine with the Compose plugin.

```bash
cp .env.example .env
docker compose up --build
```

Open the API at <http://localhost:8000> and interactive API docs at <http://localhost:8000/docs>. Check <http://localhost:8000/health>. Stop the stack with `docker compose down`; remove local practice data with `docker compose down -v`.

The included API is a small health-checked starter so the Compose stack can run immediately. Work through the staged project tasks to add the domain features.

## Learning path

1. **Foundations:** finish `docs/PROJECT_TASKS.md` Level 1 and explain the core concepts in your own words.
2. **Associate:** complete Level 2, document decisions, and include a short demo.
3. **Professional:** implement Level 3 with observability, security, and a reviewable deployment plan.
4. **Architect:** complete Level 4, including trade-offs, capacity, accessibility, and cost.
5. **Expert:** deliver the capstone, mentor a learner, and submit a contribution through a pull request.

## Repository map

```text
app/                 Minimal runnable FastAPI starter
docs/                Architecture notes and staged project tasks
.github/             Contribution issue template and CI starter
compose.yaml         Local API + PostgreSQL stack
.env.example         Safe local configuration example
```

## Data and security

Do not commit credentials, personal data, customer data, production logs, or cloud state. The Compose password is for local practice only. Put real secrets in a managed secret store, validate inputs, apply least privilege, and review access before deployment. Security labs in this repository are defensive and must run only in systems you own or are explicitly authorized to assess.

## Contributions

See [CONTRIBUTING.md](CONTRIBUTING.md). Beginner-friendly improvements include documentation fixes, sample datasets without personal information, accessibility improvements, and additional exercises with answer explanations.

## License

MIT. See [LICENSE](LICENSE). Any third-party tools, APIs, datasets, and trademarks remain subject to their respective terms.
