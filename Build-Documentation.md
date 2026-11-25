This guide covers the released SunsetTracker snapshot used for verification. It records tools, dependencies, configuration,
setup, builds, tests, local startup, and the Compose deployment.

# Prerequisites

| Tool | Version | Used for |
|---|---|---|
| Git | Installed | Clone and fetch the project and configured reference source |
| Python | 3.12 | Backend and ingestion pipeline |
| uv | Installed | Install the locked backend environment |
| Node.js | 20 or 22 | Frontend install, checks, and build |
| npm | Bundled with Node.js | Frontend dependencies and scripts |
| Docker Desktop with Compose v2 | Current version | Run the backend, frontend, and Neo4j services |

Use Node 20 or 22 for frontend commands. The frontend CI workflow checks both versions; its container image is built with Node 22.

The step-06 `ingest` command fetches the private reference repository configured for the pipeline. Ensure Git has read access before running it.

Ollama is optional. The backend starts with a mock provider when no model endpoint is configured. A real provider needs an OpenAI-compatible endpoint and a model name. Tests use local fixtures and do not require the partner reference repositories.
On Windows, start Docker Desktop before Compose commands. The full step-06 `ingest` run fails on Windows because a filename under `proxy` is not allowed. Use WSL for the full ingest, or run `persist-handoff` on an existing handoff. Enable Windows long paths before running the pipeline tests.

# Dependencies

The lockfiles define the reproducible dependency sets. Install them from the repository root as described on "Clone and setup".

## Backend

The backend and ingestion pipeline share `backend/pyproject.toml` and `backend/uv.lock`. Run `uv sync --locked` from `backend/` to install runtime and development dependencies.

The query API uses FastAPI, Uvicorn, Pydantic, and httpx2. The ingestion pipeline uses Graphify and a set of Tree-sitter language parsers. Backend development checks use Ruff, ty, and pytest. The lockfile pins the resolved package versions.

## Frontend

The frontend uses React 19, React DOM, Vite, and TypeScript. Its UI dependencies include Mermaid and lucide-react. The development and test toolchain includes Tailwind CSS, ESLint, and Vitest.

Run `npm ci` in `frontend/` to install the exact dependency versions from `package-lock.json`. Do not use `npm install` for the documented clean setup.

## Containers

The optional Compose deployment builds a Python 3.12 backend image and a Node 22-built frontend served by nginx. Container builds use the backend uv lockfile and frontend npm lockfile. Ollama is not included in either image.

# Environment variables

The documented default build and local Compose run use the checked-in defaults. A root `.env` file is only needed when changing settings.

## Compose ports and graph connection

| Variable | Default | Use |
|---|---:|---|
| `BACKEND_PORT` | `8000` | Host port for the backend container |
| `FRONTEND_PORT` | `3000` | Host port for the frontend container |
| `NEO4J_PORT` | `7687` | Host Bolt port for Neo4j |
| `NEO4J_URI` | `bolt://neo4j:7687` in Compose | Backend container connection to Neo4j |
| `CORS_ORIGINS` | `http://localhost:3000,http://127.0.0.1:3000` | Browser origins accepted by the backend |

The host-side ingestion CLI defaults to `bolt://localhost:7687`. The Compose Neo4j service uses the development login `neo4j` / `change-this`.

# Clone and setup

## Clone the verified snapshot

Run from the directory where you want the repository folder created:

~~~bash
git clone https://github.com/amosproj/amos2026ws01-legacy-migrator.git
cd amos2026ws01-legacy-migrator
git checkout sprint-05-release
~~~

This is the `develop` snapshot used for this guide.

## Set up the backend

From the repository root:

~~~bash
cd backend
uv sync --locked
~~~

This installs the API, ingestion pipeline, and development tools into the shared backend environment.

## Set up the frontend

Use Node 20 or 22. From the repository root:

~~~bash
cd frontend
npm ci
~~~

The backend and frontend lockfiles keep installs reproducible.

# Build

## Backend environment

From the repository root:

~~~bash
cd backend
uv sync --locked
~~~

The backend API and code-ingestion pipeline use the same locked Python environment.

## Frontend bundle

From the repository root:

~~~bash
cd frontend
npm ci
npm run build
~~~

The build runs TypeScript compilation followed by Vite. The production files are written to `frontend/dist/`.

## Container images

From the repository root:

~~~bash
docker compose build
~~~

Compose builds the backend and frontend images. The Neo4j service uses the image declared in `docker-compose.yml`.


# Automated tests

The backend and frontend have separate test and check commands.

## Backend checks

Run from `backend/`:

~~~bash
uv sync --locked
uv run ruff check .
uv run ruff format --check .
uv run ty check
uv run pytest tests -v
uv run --directory code-ingestion-pipeline --project .. pytest tests -v
uv run python -m compileall -q app shared_contracts code-ingestion-pipeline/src
~~~

The ingestion suite covers step-06 extraction, canonical handoff files, Neo4j persistence, and typed symbol-query data with source spans. Its Neo4j integration tests run when `NEO4J_TEST_URI` points to a disposable Neo4j instance.

To run the persistence integration tests, start the disposable test server from the repository root using Bash or WSL:

~~~bash
docker run --rm -d --name neo4j-test \
  -p 127.0.0.1:17687:7687 \
  -e NEO4J_AUTH=neo4j/test-only-password \
  neo4j:2026.10.2
~~~

From `backend/`, set `NEO4J_TEST_URI` and run the persistence tests:

~~~bash
NEO4J_TEST_URI=bolt://localhost:17687 uv run --directory code-ingestion-pipeline --project .. pytest tests/test_neo4j_persistence.py -v
~~~

In PowerShell, set `$env:NEO4J_TEST_URI = 'bolt://localhost:17687'` first, then run `uv run --directory code-ingestion-pipeline --project .. pytest tests/test_neo4j_persistence.py -v`.

Stop the temporary server when the tests finish:

~~~bash
docker stop neo4j-test
~~~

## Frontend checks

Run from `frontend/` with Node 20 or 22:

~~~bash
npm ci
npm run lint
npm run typecheck
npm test
npm run build
~~~

The GitHub Actions frontend workflow runs these checks on Node 20 and Node 22. The backend workflow runs the backend checks on pushes and pull requests to `main` and `develop.

# Start

The following local start path was verified with the mock provider. It does not start Ollama and does not need an API key.

## Start the backend

From the repository root:

~~~bash
cd backend
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
~~~

In a second terminal, check the health endpoint:

~~~bash
curl -fsS http://127.0.0.1:8000/api/health
~~~

The verified response was HTTP 200 with status `ok` and model `mock`.

## Start the frontend

After installing dependencies, start the development server from `frontend/`:

~~~bash
npm run dev
~~~

Open the local URL printed by Vite. The configured port is 3000; if that port is occupied, Vite tries the next available port. In the verification environment it selected 3001.

Vite's development and preview servers proxy `/api` to `http://127.0.0.1:8000`. This was checked through both servers.

## Preview the production build

After `npm run build`, the production bundle can be served locally:

~~~bash
npm run preview
~~~

Vite's preview server also proxies `/api` to port 8000. Stop the foreground server with Ctrl+C when finished.

# Deployment

Docker Compose builds and runs the backend, frontend, and Neo4j for local use.

## Services and ports

| Service | Host port | Container port |
|---|---:|---:|
| Backend | 8000 | 8000 |
| Frontend | 3000 | 80 |
| Neo4j Bolt | 7687 | 7687 |

## Start the application

From the repository root:

~~~bash
docker compose up -d --build
docker compose ps
curl -fsS http://localhost:8000/api/health
curl -fsS http://localhost:3000/
~~~

The Compose defaults publish the backend on 8000 and frontend on 3000. The frontend image uses `http://localhost:8000` as its backend URL.

Stop the services with:

~~~bash
docker compose down
~~~

## Ingest step-06 facts into Neo4j

The step-06 pipeline writes canonical entities and relationships to Neo4j and saves the run handoff under `backend/code-ingestion-pipeline/.cache/ingestion/`. The private reference repository configured for the pipeline must be readable through Git before running `ingest`.

Start Neo4j from the repository root:

~~~bash
docker compose up -d neo4j
docker compose exec -T neo4j cypher-shell -u neo4j -p change-this "RETURN 1;"
~~~

Install the backend environment and run the step-06 ingest:

~~~bash
cd backend
uv sync --locked
cd code-ingestion-pipeline
uv run --project .. ingest --stage step-06
~~~

The command prints the run directory and snapshot counts. Keep the handoff directory if it may need to be imported again.

To import a handoff that already exists without rerunning checkout and extraction, run from `backend/code-ingestion-pipeline/` and replace `<existing-run>` with its directory name:

~~~bash
uv run --project .. persist-handoff --handoff-dir .cache/ingestion/<existing-run>
~~~

 `backend/app/symbol_query.py` reads source-backed symbol records from an `entities.jsonl` handoff and returns typed symbol results with source spans. This is a backend helper exercised by the step-06 tests, separate from the Neo4j persistence command.

# Verification log

## Snapshot and environment

| Item | Recorded value |
|---|---|
| Verification date | 2026-11-24 |
| Branch snapshot | `develop`, commit `ed26dd80d27c235c862b21ddcca6c3abcce37251` |
| Operating system | macOS 26.3.1, Apple silicon |
| Python / uv | Python 3.12.0 / uv 0.13.6 |
| Docker / Compose | Docker Engine 24.0.6 / Compose v2.22.0-desktop.2 |
| Frontend runtime | Node 22.23.5 / npm 10.9.9 |

## Backend

| Command | Result |
|---|---|
| `uv sync --locked` | Passed |
| `uv run --locked ruff check .` | Passed |
| `uv run --locked ruff format --check .` | 69 files formatted |
| `uv run --locked ty check` | Passed |
| `uv run --locked pytest tests -q` | 36 passed |
| `uv run --locked --directory code-ingestion-pipeline --project .. pytest tests -q` | 128 passed, 16 skipped; three Graphify cache warnings |
| `NEO4J_TEST_URI=bolt://localhost:17687 uv run --locked --directory code-ingestion-pipeline --project .. pytest tests/test_neo4j_persistence.py -v` | 15 passed against a disposable Neo4j 2026.10.2 instance |
| `uv run --locked python -m compileall -q app shared_contracts code-ingestion-pipeline/src` | Passed |

## Frontend

Frontend checks ran with Node 22 in the `node:22-alpine` container:

| Command | Result |
|---|---|
| `npm ci` | Passed |
| `npm run lint` | Passed |
| `npm run typecheck` | Passed |
| `npm test` | 17 passed across 5 files |
| `npm run build` | Passed |

## Step-06 and Compose

| Command | Result |
|---|---|
| `docker compose config` | Passed; ports map backend 8000, frontend 3000, and Neo4j 7687 |
| `docker compose --progress quiet -p docs-step06-verify build` | Passed; backend and frontend images built from the checked-out develop snapshot |
| `docker compose -p docs-step06-verify up -d neo4j` | Started Neo4j 2026.10.2; `cypher-shell` returned 1 for `RETURN 1` |
| `NEO4J_URI=bolt://localhost:7687 uv run --locked --project .. ingest --stage step-06` | Passed; loaded 143 files and persisted 754 entities and 1,890 relationships |
| `NEO4J_URI=bolt://localhost:7687 uv run --locked --project .. persist-handoff --handoff-dir .cache/ingestion/20261124T154255Z-9abjhyyi` | Passed; imported the same 754 entities and 1,890 relationships |
| Neo4j count query for the resulting snapshot | Returned 754 observations and 1,890 relationships |

The default application ports 3000 and 8000 were occupied by another local Compose stack, so this verification did not start the full application stack on those ports.

# Troubleshooting

## Docker commands cannot reach the engine

Start Docker Desktop, wait for the engine to report ready, then retry the Compose command.

## Neo4j connection fails

From the repository root, start the service and check its logs:

~~~bash
docker compose up -d neo4j
docker compose logs neo4j
~~~

The ingestion CLI runs on the host and connects to `bolt://localhost:7687`. The backend container connects to Neo4j as `bolt://neo4j:7687` on the Compose network.

## Step-06 ingest cannot fetch the reference source

Check that Git credentials can read the private repository configured in `backend/code-ingestion-pipeline/config/reference-source.yaml`.

## Windows path errors

The full step-06 `ingest` run hits a filename under `proxy` that Windows does not allow. Use WSL for that run, or use `persist-handoff` with a handoff produced elsewhere. Enable Windows long paths before running pipeline tests.

## A required port is busy

The Compose defaults use host ports 3000, 8000, and 7687. Stop the process using the required port, then retry.