# CLAUDE.md — MiroFish

## Project Overview

MiroFish is a multi-agent AI prediction engine that simulates social/economic systems through swarm intelligence. It extracts seed information from real-world data (news, reports, narratives), builds knowledge graphs, and runs high-fidelity simulations with thousands of intelligent agents across dual platforms (Twitter-like and Reddit-like). Users can inject variables and observe predicted outcomes.

**License:** AGPL-3.0
**Live Demo:** https://666ghj.github.io/mirofish-demo/

## Tech Stack

- **Backend:** Python 3.11+ (Flask, OpenAI SDK, Zep Cloud, CAMEL-AI OASIS)
- **Frontend:** Vue 3 + Vite, D3.js for graph visualization, Axios for HTTP
- **Package Management:** `uv` (Python), `npm` (Node.js)
- **Containerization:** Docker + Docker Compose
- **CI/CD:** GitHub Actions → GHCR (triggered on git tags)

## Repository Structure

```
MiroFish/
├── backend/                    # Python Flask backend
│   ├── app/
│   │   ├── api/                # Flask blueprints (graph, simulation, report)
│   │   ├── services/           # Core business logic
│   │   ├── models/             # Data models (project, task)
│   │   ├── utils/              # Helpers (LLM client, file parser, retry, logging)
│   │   ├── __init__.py         # Flask app factory
│   │   └── config.py           # Configuration (env vars)
│   ├── scripts/                # Standalone simulation scripts
│   ├── run.py                  # Backend entry point
│   ├── pyproject.toml          # Python project config
│   └── requirements.txt        # Dependencies
├── frontend/                   # Vue 3 + Vite frontend
│   ├── src/
│   │   ├── components/         # Vue components (Step1-5, GraphPanel, etc.)
│   │   ├── views/              # Page-level components
│   │   ├── api/                # API client modules
│   │   ├── router/             # Vue Router
│   │   ├── store/              # State management
│   │   └── main.js             # Vue app entry
│   ├── vite.config.js          # Vite config (proxy → localhost:5001)
│   └── package.json            # Frontend dependencies
├── static/                     # Static images/logos
├── .github/workflows/          # CI/CD (docker-image.yml)
├── Dockerfile                  # Multi-stage build
├── docker-compose.yml          # Service orchestration
├── package.json                # Root-level npm scripts
├── .env.example                # Environment variable template
├── README.md                   # Chinese documentation
└── README-EN.md                # English documentation
```

## Quick Start Commands

```bash
# Install all dependencies (frontend + root)
npm run setup

# Install everything including backend Python deps
npm run setup:all

# Run both frontend and backend concurrently
npm run dev

# Run backend only (Flask on :5001)
npm run backend

# Run frontend only (Vite on :3000)
npm run frontend

# Production build
npm run build
```

Backend uses `uv` for Python dependency management:
```bash
cd backend && uv sync          # Install Python deps
cd backend && uv run python run.py  # Start backend directly
```

## Environment Configuration

Copy `.env.example` to `.env` at project root. Required variables:

| Variable | Description |
|----------|-------------|
| `LLM_API_KEY` | API key for any OpenAI SDK-compatible LLM |
| `LLM_BASE_URL` | LLM API endpoint (default: Alibaba Bailian) |
| `LLM_MODEL_NAME` | Model name (default: `qwen-plus`) |
| `ZEP_API_KEY` | Zep Cloud API key for knowledge graph storage |

Optional boost LLM config: `LLM_BOOST_API_KEY`, `LLM_BOOST_BASE_URL`, `LLM_BOOST_MODEL_NAME`

**Important:** Never commit `.env` files. They are in `.gitignore`.

## Architecture & Workflow

The app follows a 5-step pipeline:

1. **Graph Build** — Upload documents (PDF/MD/TXT) → extract ontology via LLM → build knowledge graph in Zep
2. **Environment Setup** — Filter entities, select simulation platforms (Twitter/Reddit), configure agents
3. **Simulation** — Generate OASIS agent profiles → run dual-platform parallel simulation
4. **Report** — AI-powered ReACT agent generates analysis reports using graph tools
5. **Interaction** — Chat with individual simulated agents or the report agent

### Backend Service Layer

- `TextProcessor` / `FileParser` — Document ingestion and chunking
- `OntologyGenerator` — LLM-based entity/relationship extraction
- `GraphBuilderService` — Zep knowledge graph construction
- `OasisProfileGenerator` — Convert entities to OASIS agent profiles
- `SimulationConfigGenerator` — LLM-generated simulation parameters
- `SimulationRunner` — Parallel OASIS Twitter+Reddit execution
- `ReportAgent` — Multi-round ReACT reasoning with tool calling
- `ZepToolsService` — Tools for graph queries (search, insight_forge, panorama, interview)

### Async Task Pattern

Long-running operations return a `task_id` immediately. Clients poll `GET /status/<task_id>` for progress. This applies to: ontology generation, graph building, profile generation, config generation, simulation, and report generation.

## API Structure

Three blueprint groups registered at `/api/`:

- **`/api/graph/*`** — Document upload, project management, ontology extraction, graph building/visualization
- **`/api/simulation/*`** — Simulation lifecycle (create, configure, start, pause, resume, stop, results)
- **`/api/report/*`** — Report generation, retrieval, download, chat

Standard response format:
```json
{
  "success": true,
  "data": {},
  "error": null,
  "task_id": "task_xxxx"
}
```

## Code Conventions

### Commit Messages
Use conventional commits: `feat(scope)`, `fix(scope)`, `docs(scope)`, `style(scope)`, `refactor(scope)`

### Python
- PEP 8 naming conventions
- Type hints with `typing` module
- Flask app factory pattern (`app/__init__.py`)
- Services are class-based with dependency injection of config
- Pydantic v2 for data validation

### JavaScript/Vue
- Vue 3 Composition API
- ES6 modules throughout
- API calls centralized in `src/api/` modules
- D3.js for graph visualization
- Fonts: JetBrains Mono, Space Grotesk, Noto Sans SC

### General
- No automated linting/formatting tools configured
- No pre-commit hooks
- Comments in Chinese are common throughout the codebase — maintain this convention
- File upload limit: 50MB; allowed formats: PDF, MD, TXT, Markdown

## Testing

- Framework: pytest + pytest-asyncio (in dev dependencies)
- No dedicated test directory; tests are script-based in `backend/scripts/`
- Run tests: `cd backend && uv run pytest`

## Docker

```bash
# Build and run
docker compose up --build

# Ports: 3000 (frontend), 5001 (backend)
# Volume: ./backend/uploads persisted
```

CI/CD builds multi-arch images on git tags and pushes to GHCR.

## Key Files to Know

| File | Purpose |
|------|---------|
| `backend/app/api/simulation.py` | Simulation API endpoints (~2700 lines) |
| `backend/app/services/simulation_runner.py` | OASIS simulation execution (~1760 lines) |
| `backend/app/services/report_agent.py` | ReACT report generation (~2570 lines) |
| `backend/app/services/oasis_profile_generator.py` | Agent personality generation (~1200 lines) |
| `backend/app/services/zep_tools.py` | Zep graph interaction tools (~1735 lines) |
| `frontend/src/components/Step4Report.vue` | Report visualization (~5150 lines) |
| `frontend/src/components/Step2EnvSetup.vue` | Environment configuration UI (~2600 lines) |
| `backend/app/config.py` | All configuration with env var loading |

## Data Persistence

- Projects stored in `backend/uploads/projects/<project_id>/` as JSON
- Simulations stored in `backend/uploads/simulations/`
- Reports stored in `backend/uploads/reports/<report_id>/`
- Knowledge graphs stored in Zep Cloud (external service)
- The `backend/uploads/` directory is gitignored
