This guide covers the released SunsetTracker snapshot used for verification. It records tools, dependencies, configuration,
setup, builds, tests, local startup, and the Compose deployment.

# Prerequisites

These versions were used for the verification unless described as optional.

| Tool | Version used | Required for |
|---|---|---|
| Git | 2.46.2 | Clone and checkout |
| Python | 3.12.0 | Backend and ingestion pipeline |
| uv | 0.13.6 | Backend environment and locked dependencies |
| Node.js | 22.23.5 | Frontend install, checks, and build |
| npm | 10.9.2 | Frontend dependencies and scripts |
| Docker Engine | 24.0.6 | Optional container deployment |
| Docker Compose | v2.22.0-desktop.2 | Optional container deployment |

Python 3.12 is pinned in `.python-version`. The frontend CI workflow runs Node 20 and Node 22; Node 22.23.5 was used here. Several locked frontend packages report unsupported-engine warnings under Node 23, so use the CI-supported versions.

Docker Engine and Compose are optional for local development. Docker Desktop is not a requirement; use an Engine and Compose v2 installation supported by your operating system. The verified environment used Docker Desktop on macOS.

Ollama is optional. The backend starts with a mock provider when no model endpoint is configured. A real provider needs an OpenAI-compatible endpoint and a model name. Tests use local fixtures and do not require the partner reference repositories.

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

The mock provider is the default. No model endpoint or API key is required for local setup, builds, tests, or the verified Compose smoke check.

## Backend variables

| Variable | Required | Default | Read by / effect |
|---|---|---|---|
| `CORS_ORIGINS` | Optional | Backend code: localhost and 127.0.0.1 on ports 3000 and 5173. Compose overrides this to localhost and 127.0.0.1 on port 3000. | `backend/app/main.py`; comma-separated browser origins allowed by the API. |
| `LLM_BASE_URL` | Optional | Unset; mock provider is selected. | `backend/app/llm.py`; base URL of an OpenAI-compatible endpoint. |
| `LLM_NAME` | Optional | Unset; mock provider is selected. | `backend/app/llm.py`; model identifier. Both URL and name must be set to select the real provider. |
| `LLM_API_KEY` | Optional | Empty | `backend/app/llm.py`; optional for local endpoints and needed by external endpoints that require a key. Compose does not currently pass this variable into the backend container. |
| `LLM_TIMEOUT_SECONDS` | Optional | 600 seconds | `backend/app/llm.py`; provider request timeout. Compose does not currently pass this variable into the backend container. |
| `LLM_EXTRA_BODY` | Optional | Empty object | `backend/app/llm.py`; JSON object merged into completion requests. Compose passes this through. |

The backend run scripts also read `HOST`, `PORT`, and `OLLAMA_PORT`; the Linux script defaults the API to 127.0.0.1:8000 and Ollama to 11434. These script-specific overrides were not part of the verified start path.

## Compose variables

| Variable | Required | Default | Read by / effect |
|---|---|---|---|
| `BACKEND_PORT` | Optional | 8000 | `docker-compose.yml`; host port mapped to backend container port 8000. |
| `FRONTEND_PORT` | Optional | 3000 | `docker-compose.yml`; host port mapped to frontend container port 80. |

The root `.env.example` contains these port settings and sample LLM settings. Compose reads a root `.env` file when one exists; a `.env` file is unnecessary for the default mock setup. For non-Compose backend runs, set variables in the process environment: the backend does not load `backend/.env` automatically. The root and backend `.env` files are ignored by Git, while the example files remain tracked.

## Frontend Vite variables

Vite exposes only variables prefixed with `VITE_` to frontend source. The sprint-05 example file declares the following:

| Variable | Example default | Read by / effect at this tag |
|---|---|---|
| `VITE_BACKEND_URL` | `http://localhost:8000` | Read by `frontend/src/services/api.ts` and `diffApi.ts` and baked in at build time. In development, leaving it unset keeps requests relative so the Vite dev/preview proxy can forward `/api`. |
| `VITE_USE_MOCK_DIFF_API` | `true` | Declared in `frontend/.env.example`; no frontend source read was found at this tag. |
| `VITE_USE_MOCK_AUTH_API` | `true` | Declared in `frontend/.env.example`; no frontend source read was found at this tag. |
| `VITE_API_CHAT_PATH` | `/api/chat` | Declared in the example; not read by frontend source at this tag. |
| `VITE_API_DIFF_EXPLAIN_PATH` | `/api/diff/explain` | Declared in the example; not read by frontend source at this tag. |
| `VITE_API_REPOSITORIES_PATH` | `/api/repositories` | Declared in the example; not read by frontend source at this tag. |
| `VITE_API_HEALTH_PATH` | `/api/health` | Declared in the example; not read by frontend source at this tag. |
| `VITE_API_AUTH_SESSION_PATH` | `/api/auth/session` | Declared in the example; not read by frontend source at this tag. |
| `VITE_API_AUTH_START_PATH` | `/api/auth/{provider}/start` | Declared in the example; not read by frontend source at this tag. |
| `VITE_API_AUTH_LOGOUT_PATH` | `/api/auth/logout` | Declared in the example; not read by frontend source at this tag. |
| `VITE_MOCK_CHAT_DELAY_MS` | `650` | Declared in the example; no frontend source read was found at this tag. |
| `VITE_MOCK_DIFF_DELAY_MS` | `450` | Declared in the example; no frontend source read was found at this tag. |
| `VITE_MOCK_REPOSITORIES_DELAY_MS` | `250` | Declared in the example; no frontend source read was found at this tag. |

The Dockerfile default for `VITE_BACKEND_URL` is `http://localhost:8000`. The Compose file does not pass the root `.env` value as a frontend build argument. The documented default ports match that baked URL; a non-default backend host port needs a frontend build that points to that port. This non-default frontend-to-backend wiring was not verified.

Never commit real credentials. Use placeholders in examples and keep secrets in a local ignored environment file.

# Clone and setup

This procedure checks out the released verification snapshot, not the moving `develop` branch.

## Clone the repository

Run from the directory where you want the repository folder created:

~~~bash
git clone --no-checkout https://github.com/amosproj/amos2026ws01-legacy-migrator.git
cd amos2026ws01-legacy-migrator
git checkout sprint-05-release
~~~

The verification checkout resolved to `4ca343e28c87824856b5f5fb9d6a91cdc976d044`.

## Set up the backend

Use Python 3.12 and uv. From the repository root:

~~~bash
cd backend
uv sync --locked
~~~

This installs the query API, ingestion pipeline, and development tools into the shared backend environment. The API and pipeline use the same lockfile.

## Set up the frontend

Use Node 20 or Node 22. From the repository root:

~~~bash
cd frontend
npm ci
~~~

No `.env` file is needed for the default mock provider. See [Environment variables](Environment-variables) before configuring a real provider.

# Build

## Backend

The Python service is run from source; this tag does not define a separate backend bundle command. Synchronize the locked environment from `backend/`:

~~~bash
cd backend
uv sync --locked
~~~

The optional backend container image build is part of the Compose procedure on the "Deployment" page.

## Frontend

Install the locked packages and produce the static production bundle from `frontend/`:

~~~bash
cd frontend
npm ci
npm run build
~~~

The build runs TypeScript compilation followed by Vite. The generated site is placed in `frontend/dist/`. A successful build may emit a chunk-size advisory for the bundled diagramming libraries; the command still exits successfully.

# Automated tests

The backend and frontend use separate CI workflows. The local commands below were run on the verification tag.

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

The API startup check uses FastAPI's test client and enters its application lifespan:

~~~bash
uv run python -c "
from fastapi.testclient import TestClient
from app.main import app
with TestClient(app) as client:
    r = client.get('/api/health')
    print(r.status_code, r.text)
    assert r.status_code == 200, r.text
"
~~~

The GitHub Actions backend workflow performs the same lint, formatting, typing, test, compile, and health checks on pushes and pull requests to `main` and `develop`.

## Frontend checks

Run from `frontend/`:

~~~bash
npm ci
npm run lint
npm run typecheck
npm test
npm run build
~~~

The GitHub Actions frontend workflow runs these checks on Node 20 and Node 22 for pushes and pull requests to `main` and `develop`. Its test command is `npm test`, which runs `vitest run`.

## Verification result

The API suite passed 28 tests. The ingestion suite passed 101 tests and skipped one optional real-reference-source test. The frontend suite passed 17 tests across five files. Lint, formatting, typing, compilation, health, and production build checks passed. The ingestion suite printed three Graphify cache-index runtime warnings while still passing.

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

The tag provides a local Docker Compose deployment for a single machine. No cloud or Kubernetes production deployment path is defined in the verified tree.

## Default ports and images

| Service | Host URL | Container port | Image name |
|---|---|---:|---|
| Backend | `http://localhost:8000` | 8000 | `ghcr.io/amosproj/amos2026ws01-legacy-migrator-backend:latest` |
| Frontend | `http://localhost:3000` | 80 | `ghcr.io/amosproj/amos2026ws01-legacy-migrator-frontend:latest` |

Compose builds both images from the checked-out source. By default, the backend uses the mock provider. Ollama is outside the images.

## Start and verify Compose

The default host ports are 8000 and 3000. In the verification environment, port 8000 was already occupied, so the successful smoke check used 8001 and 3001:

~~~bash
FRONTEND_PORT=3000 BACKEND_PORT=8000 docker compose up --build -d
curl -fsS http://localhost:8000/api/health
curl -fsS http://localhost:3000/
docker compose down
~~~

The build completed and both containers started. The backend health endpoint and frontend document each returned HTTP 200. The default-port attempt could not bind port 8000; see "Troubleshooting".

Changing the backend host port alone does not reconfigure the URL baked into the frontend bundle. The Dockerfile defaults `VITE_BACKEND_URL` to `http://localhost:8000`, and this Compose file does not pass a custom build argument. The successful alternate-port check verified the two published endpoints separately; it did not verify a frontend chat call to the backend at port 8001.

## LLM configuration

No LLM settings are needed for the mock provider. Compose forwards `LLM_BASE_URL`, `LLM_NAME`, and `LLM_EXTRA_BODY` to the backend. It does not forward `LLM_API_KEY` or `LLM_TIMEOUT_SECONDS`; those variables are available to non-container backend runs, but are not wired through this Compose file at this tag.

## Scope

This procedure is for local deployment. Do not treat the GHCR image workflow as evidence of a cloud deployment. The workflow builds and publishes container images on configured branch and version-tag events.

# Verification log

## Baseline

| Item | Recorded value |
|---|---|
| Verification dates | 2026-11-22 to 2026-11-23 (Europe/Berlin) |
| Release tag | `sprint-05-release` |
| Commit | `4ca343e28c87824856b5f5fb9d6a91cdc976d044` |
| Commit date | 2026-11-19 |
| Mid-project tag | `mid-project-release` was absent from local and remote tag refs |
| Mainline | `main`; remote HEAD points to `origin/main` |
| OS | macOS 26.3.1, Apple silicon; Darwin kernel 25.3.0 |
| Git | 2.46.2 |
| Python / uv | Python 3.12.0 / uv 0.13.6 |
| Node / npm | Node 22.23.5 / npm 10.9.2 |
| Docker | Client 26.0.0; Engine 24.0.6; Compose v2.22.0-desktop.2 |

A clean clone was checked out at the release tag. No partner reference system was run.

## Clone commands

| Command | Exit | Result |
|---|---:|---|
| `git clone --no-checkout https://github.com/amosproj/amos2026ws01-legacy-migrator.git` | 0 | Clean clone created. |
| `git checkout sprint-05-release` | 0 | Detached checkout at the release tag. |
| `git rev-parse HEAD` | 0 | Returned `4ca343e28c87824856b5f5fb9d6a91cdc976d044`. |
| `git ls-remote --tags origin refs/tags/mid-project-release` | 0 | No matching remote tag ref. |

## Backend commands

| Command (run from `backend/`) | Exit | Result |
|---|---:|---|
| `uv sync --locked` | 0 | Environment created from lockfile. |
| `uv run ruff check .` | 0 | Passed. |
| `uv run ruff format --check .` | 0 | 61 files already formatted. |
| `uv run ty check` | 0 | Passed. |
| `uv run pytest tests -v` | 0 | 28 passed. |
| `uv run --directory code-ingestion-pipeline --project .. pytest tests -v` | 0 | 101 passed, 1 skipped; three Graphify runtime warnings. |
| `uv run python -m compileall -q app shared_contracts code-ingestion-pipeline/src` | 0 | Passed. |
| FastAPI TestClient health check shown on [Automated tests](Automated-tests) | 0 | HTTP 200, model `mock`. |

## Frontend commands

Commands ran from `frontend/` with Node 22.23.5 on PATH.

| Command | Exit | Result |
|---|---:|---|
| `npm ci` | 0 | Installed 341 packages; npm reported 9 moderate audit findings. |
| `npm run typecheck` | 0 | Passed. |
| `npm run lint` | 0 | Passed. |
| `npm run test` | 0 | 17 passed across five files. |
| `npm test` | 0 | 17 passed across five files. |
| `npm run build` | 0 | Production bundle built; Vite emitted a chunk-size advisory. |
| `npm run dev` | 130 after manual stop | Started on port 3001 because 3000 was occupied; UI returned HTTP 200 and `/api/health` was proxied with HTTP 200. |
| `npm run preview` | 130 after manual stop | Started on port 3001; preview and proxied health checks returned HTTP 200. |

The long-running servers were stopped with Ctrl+C after checking their endpoints.

## Container commands

| Command | Exit | Result |
|---|---:|---|
| `docker info --format '{{.ServerVersion}}'` | 0 | Engine 24.0.6. |
| `docker compose config` | 0 | Compose configuration parsed with defaults. |
| `docker compose up --build` | 1 | Both images built; container start failed because host port 8000 was already allocated. |
| `FRONTEND_PORT=3000 BACKEND_PORT=8000 docker compose up --build -d` | 0 | Both containers started from source-built images. |
| `curl -fsS http://localhost:8000/api/health` | 0 | Backend returned status `ok`, model `mock`. |
| `curl -fsS http://localhost:3000/` | 0 | Frontend returned its HTML document. |
| `docker compose down` | 0 | Containers and Compose network removed. |
| `docker compose ps --all` | 0 | No containers remained in the verification project. |

An earlier `docker compose up --build -d` attempt was interrupted with exit 130 while BuildKit waited for base-image metadata. The later foreground build resolved metadata, built both images, and reached the port conflict above.

## Tag checks

`git ls-remote --tags origin refs/tags/mid-project-release` exited 0 and returned no ref. The clean checkout reported the verification SHA shown above.

# Troubleshooting

Only issues observed during verification are listed here.

## Host port is already allocated

The default Compose startup reported:

~~~text
Bind for 0.0.0.0:8000 failed: port is already allocated
~~~

Port 8000 was already bound by another Docker Desktop service. The successful Compose smoke check used host ports 8001 and 3001. If the backend host port is changed, also ensure the frontend bundle points at that backend URL; the current Compose file does not pass a custom `VITE_BACKEND_URL` build argument.

## Vite selects a different port

Port 3000 was occupied. Both `npm run dev` and `npm run preview` selected port 3001 and continued to serve the UI and proxy `/api`. Use the URL printed by Vite.

## Node 23 engine warnings

An initial dependency installation using Node 23 completed but printed `EBADENGINE` warnings for locked packages. Repeating the install and checks on Node 22.23.5 completed without those warnings. CI uses Node 20 and Node 22; use one of those versions.
