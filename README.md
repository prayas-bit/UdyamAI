<div align="center">

# UdyamAI

**AI-powered business intelligence for micro-entrepreneurs.**

[![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

[Live Demo](https://udyam-ai-eight.vercel.app/) · [Documentation](docs/) · [Pull Requests](https://github.com/prayas-bit/UdyamAI/pulls)

</div>

## Overview

UdyamAI helps entrepreneurs in rural and semi-urban India make informed business decisions. It combines AI-assisted guidance, local market intelligence, financial planning, and government scheme discovery in one platform.

## Features

- **Scheme discovery** — Identify relevant government schemes, subsidies, and financing options.
- **Market intelligence** — Evaluate local demand, competition, demographics, and infrastructure using geospatial data.
- **Business feasibility** — Assess business risks and opportunities through feasibility scoring and SWOT analysis.
- **Financial planning** — Estimate project costs, EMIs, working capital, cash flow, and break-even points.
- **AI advisor** — Get retrieval-augmented guidance in English, Hindi, and Marathi.
- **Business reports** — Generate downloadable PDF business plans and financial reports.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js, TypeScript, Tailwind CSS, Zustand |
| Backend | Python, FastAPI, SQLModel, Pydantic |
| Database | PostgreSQL, PostGIS |
| AI | OpenAI, Google Gemini, RAG, vector embeddings |
| Infrastructure | Docker, Docker Compose, Nginx |
| Testing & CI | pytest, Jest, GitHub Actions |

## Getting Started

### Prerequisites

- Docker and Docker Compose v2
- An OpenAI or Gemini API key for AI features

### Installation

```bash
git clone https://github.com/prayas-bit/UdyamAI.git
cd UdyamAI
cp .env.example .env
```

Configure `.env` using the provided example, including the database connection, API credentials, and authentication secret. Use a strong, unique `SECRET_KEY` in production. Never commit your `.env` file.

```bash
docker compose up -d --build
docker compose ps
```

| Service | URL |
| --- | --- |
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8000 |
| API documentation | http://localhost:8000/docs |

Stop the services with `docker compose down`.

## Project Structure

```text
UdyamAI/
├── .github/workflows/     # CI/CD
├── backend/              # API and business logic
├── frontend/             # Web application
├── data/                 # Geographic and market data
├── docs/                 # Technical documentation
├── infrastructure/       # Deployment configuration
├── scripts/              # Data and ingestion utilities
├── supabase/migrations/   # Database migrations
├── docker-compose.yml
├── Makefile
└── LICENSE
```

## Development

Run the following commands from the project root with the development dependencies installed:

```bash
make test       # Run tests
make lint       # Check code quality
make format     # Format source code
make typecheck  # Check TypeScript types
```

## Contributing

Contributions are welcome. Fork the repository, create a feature branch, commit your changes, and open a pull request. Ensure relevant tests and lint checks pass before submitting.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

## Acknowledgements

This repository is a fork of [shivamS0-78/UdyamAI](https://github.com/shivamS0-78/UdyamAI). Thanks to the original project authors and contributors.
