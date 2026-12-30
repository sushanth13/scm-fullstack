# SCMXpertLite (`scm-fullstack`)

A full-stack Supply Chain Management & IoT telemetry monitoring platform I designed, built, and containerized end to end using **FastAPI**, **MongoDB** (Motor / PyMongo), **Apache Kafka** (KRaft mode), **Docker Compose**, and a responsive **HTML/CSS/JS** frontend served through Jinja2.

![SCMXpertLite End-to-End Walkthrough Demo](docs/screenshots/demo.gif)

> *Note: Screenshots and the walkthrough GIF were captured directly from the repository's real `frontend/` pages (with representative sample shipment, user, and sensor telemetry data) and mirror the exact FastAPI routes and `kafka_apps/` log formats so no live database credentials are exposed.*

---

## My Individual Contribution

As the **sole developer and author of this repository** (all 27 commits), I owned the complete lifecycle—from system architecture and backend APIs to Kafka event streaming, RBAC security, frontend UI/UX, Docker orchestration, and documentation:

| Area | What I Designed & Implemented | Key Files |
| --- | --- | --- |
| **System Architecture & Unified Serving** | Designed a unified FastAPI + Jinja2 architecture serving both the REST API (`/api/*`) and static HTML/CSS/JS views from a single container, with request-logging middleware, CORS controls, and async lifespan hooks for MongoDB and background tasks. | `backend/app/main.py`, `backend/app/db.py`, `backend/app/config.py` |
| **Authentication & 3-Tier RBAC** | Built signup/login with **bcrypt** password hashing and signed **HS256 JWT Bearer tokens**, session tracking (`last_login_at`, `last_logout_at`), and a 3-tier role hierarchy (`user`, `admin`, `super_admin`) with role-gated overview and promotion/demotion endpoints. | `backend/app/auth.py`, `backend/app/models.py` |
| **Shipment Management** | Implemented full shipment creation, listing, and ObjectId lookup backed by Pydantic v2 validation and MongoDB unique indexes on `shipmentNumber`, paired with a 12-field creation form, random device selector, and live status summary cards. | `backend/app/shipments.py`, `frontend/create-shipment.html`, `frontend/shipments.html` |
| **Kafka Streaming & IoT Telemetry** | Built a decoupled **Producer → Kafka 3.6 (KRaft, no ZooKeeper) → Consumer → MongoDB** pipeline handling retry/reconnect backoff, nested payload flattening, and `Humidity` / `ts` normalization. Also created an async HTTP device simulator, a standalone TCP socket simulator, and backfill utilities for legacy documents. | `kafka_apps/producer.py`, `kafka_apps/consumer.py`, `backend/app/device_stream.py`, `backend/app/device_simulator.py`, `socket_server/server.py`, `backend/device_humidity.py`, `backend/device_timestamps.py` |
| **Frontend UI/UX & Client Helpers** | Built all 9 frontend pages with cohesive gradient cards, inline SVG iconography, a collapsible persistent sidebar, automatic RBAC navigation visibility, and a shared `api.js` fetch helper that attaches Bearer tokens and handles `401` redirects. | `frontend/*.html`, `frontend/css/*`, `frontend/js/api.js`, `frontend/js/sidebar.js` |
| **Docker, DevOps & Security Hardening** | Containerized the full stack (Kafka + Backend + Producer + Consumer) with KRaft healthchecks, heap tuning, and multi-service dependency ordering. Removed hardcoded credentials, migrated all config to `pydantic-settings` + `.env.example` templates, and locked down `.gitignore` / `.dockerignore`. | `docker-compose.yml`, `kafka_apps/docker-compose.yml`, `backend/Dockerfile`, `.env.example`, `.gitignore`, `.dockerignore` |

### Key Engineering Challenges I Solved
- **Decoupling real-time telemetry ingestion:** Moved sensor ingestion out of the request path into dedicated Kafka producer/consumer containers so API latency stays independent of event ingestion, with automatic 5-second reconnect retries on `PyMongoError`.
- **Handling mixed legacy & nested telemetry schemas:** Normalized inconsistent sensor payloads (seconds vs. milliseconds vs. ISO timestamps, top-level vs. nested `data` objects, and missing `Humidity` fields) inside both `kafka_apps/consumer.py` and `backend/app/device_stream.py`, plus added standalone backfill scripts for older records.
- **Securing routes and role transitions:** Enforced JWT validation across all protected routers, isolated user-directory visibility and role promotion strictly to `super_admin`, and prevented demotion of configured `ADMIN_EMAILS` accounts from the UI.
- **Eliminating secret leakage:** Audited and stripped hardcoded credentials from source and Compose files, introducing runtime environment injection and `.env.example` templates with documented rotation guidance.

---

## Screenshots & Demos

### 1. Authentication & Account Profile
Split-card login and signup pages backed by bcrypt hashing and JWT Bearer authentication (`POST /api/auth/token`, `POST /api/auth/signup`), plus a profile summary view displaying the signed-in user's identity and role.

| Login Page | Signup Page |
| :---: | :---: |
| ![Login Page](docs/screenshots/login.png) | ![Signup Page](docs/screenshots/signup.png) |

**My Account** (`account.html`) — displays active profile details, primary contact email, and resolved RBAC role from `GET /api/auth/me`:

![My Account Page](docs/screenshots/account.png)

### 2. Dashboard & Shipment Management
After signing in, users land on the unified dashboard (`dashboard.html`) with a collapsible sidebar (showing the **Admin** link only for `admin` / `super_admin` roles) and quick navigation to shipment creation and live device telemetry.

![Dashboard Overview](docs/screenshots/dashboard.png)

**Create New Shipment** (`create-shipment.html`) — validated 12-field form connected to `POST /api/shipments/` with route/goods dropdowns and dynamic device ID selection:

![Create New Shipment Form](docs/screenshots/create-shipment.png)

**My Shipments** (`shipments.html`) — summary stat cards (Total, Delivered, Pending, In Transit) paired with the full 12-column shipment tracking table from `GET /api/shipments/`:

![My Shipments Tracker](docs/screenshots/shipments.png)

### 3. Live IoT Device Telemetry & Kafka Streaming Pipeline
**Device Data Stream** (`device-data.html`) polls `GET /api/device/stream?limit=50` every 4 seconds and renders normalized sensor readings (Battery Level, First Sensor Temperature, Humidity, Route, and UTC-normalized Date):

![Device Data Stream](docs/screenshots/device-data.png)

**Kafka (KRaft) → MongoDB Pipeline** (`kafka_apps/producer.py` & `kafka_apps/consumer.py`) — illustrates the decoupled streaming logs and flow from simulated IoT events into the `sensor_data` topic and MongoDB `devices` collection:

![Kafka Producer and Consumer Pipeline](docs/screenshots/kafka-pipeline.png)

### 4. Admin & Super Admin RBAC Portal
**Admin Portal** (`admin.html`) — aggregates platform counts, user session timestamps (`last_login_at`, `last_logout_at`), recent shipments, and recent device events. Super admins can promote `user` accounts to limited `admin` or demote them back, while configured privileged accounts stay protected:

![Admin and Super Admin Portal](docs/screenshots/admin.png)

### 5. REST API Surface
Visual map of all 16 FastAPI endpoints grouped by router (`health & profile`, `auth`, `shipments`, and `device`), showing authorization tiers. When running the backend locally, interactive Swagger UI is served at `http://localhost:8000/docs`:

![SCMXpertLite FastAPI Endpoints](docs/screenshots/api-overview.png)

---

## Architecture

```mermaid
flowchart LR
    Browser["Web Browser (HTML/CSS/JS)"] -->|"HTTP / Bearer JWT"| Backend["FastAPI Backend (:8000)"]
    Backend -->|"Reads/Writes users, shipments, devices"| Mongo[("MongoDB Atlas")]

    Producer["Kafka Producer (kafka_apps/producer.py)"] -->|"Publishes JSON every 10s"| Kafka["Apache Kafka Broker (KRaft :9092)"]
    Kafka -->|"Topic: sensor_data"| Consumer["Kafka Consumer (kafka_apps/consumer.py)"]
    Consumer -->|"Normalizes & Inserts"| Mongo

    Sim["HTTP Device Simulator (device_simulator.py)"] -->|"POST /api/device/{id}/publish"| Backend
    Sock["TCP Socket Server (socket_server/server.py :5050)"] -.->|"Standalone JSON stream"| SockClient["External TCP Client"]
```

### Key Architectural Details
- **Unified Web Serving:** The FastAPI backend serves both the REST API (`/api/*`) and the frontend pages (`/*.html`, `/css/*`, `/js/*`) via Jinja2 templates and `StaticFiles`.
- **Decoupled Streaming Pipeline:** Sensor telemetry flows through **Kafka Producer → Kafka (`sensor_data`) → Kafka Consumer → MongoDB (`devices` collection)**. The backend reads the latest telemetry directly from MongoDB via `GET /api/device/stream`.
- **Async Backend + Sync Worker:** The API uses **Motor** (`AsyncIOMotorClient`) for non-blocking MongoDB access, while the Kafka consumer and backfill scripts use **PyMongo** (`MongoClient`).
- **Environment-Driven Configuration:** No secrets are hardcoded in source files or baked into Docker images. Services receive configuration through `.env` / runtime environment variables.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Backend API** | Python 3.10+, FastAPI, Uvicorn, Pydantic v2 (`pydantic-settings`), Jinja2 |
| **Database** | MongoDB Atlas (`motor` async driver + `pymongo` sync driver) |
| **Messaging / Streaming** | Apache Kafka 3.6.0 (KRaft, no ZooKeeper), `kafka-python` |
| **Authentication & Security** | JWT (`python-jose`, HS256), `passlib` + `bcrypt==4.3.0`, OAuth2 Bearer |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (`fetch` API) |
| **Containerization** | Docker, Docker Compose |

---

## Project Structure

```text
.
├── backend/
│   ├── app/
│   │   ├── main.py                # FastAPI app entry point, middleware, page routes, CORS
│   │   ├── config.py              # Pydantic Settings loader (reads backend/.env locally)
│   │   ├── db.py                  # Motor connection lifecycle & index creation
│   │   ├── auth.py                # Signup, login, JWT auth, RBAC, admin endpoints
│   │   ├── shipments.py           # Shipment create/list/detail endpoints
│   │   ├── device_stream.py       # Device publish & telemetry stream endpoints
│   │   ├── models.py              # Pydantic request/response schemas
│   │   ├── kafka.py               # Lifecycle stub (actual Kafka runs in kafka_apps/)
│   │   └── device_simulator.py    # Async HTTP telemetry simulator
│   ├── device_humidity.py         # Backfill utility for Humidity field on devices
│   ├── device_timestamps.py       # Backfill utility for ts/Timestamp fields on devices
│   ├── Dockerfile                 # Backend image (built with repo root as context)
│   ├── .dockerignore
│   ├── .env.example               # Template for local backend runs
│   └── requirements.txt
├── frontend/
│   ├── index.html                 # Landing / redirect to login
│   ├── login.html                 # Login page
│   ├── signup.html                # Account registration page
│   ├── dashboard.html             # Main overview dashboard
│   ├── shipments.html             # Shipments list & inspection
│   ├── create-shipment.html       # Create shipment form
│   ├── device-data.html           # Live/latest MongoDB device telemetry view
│   ├── account.html               # Current user profile
│   ├── admin.html                 # Admin/Super Admin overview & role management
│   ├── css/                       # global, sidebar, dashboard, badges stylesheets
│   └── js/                        # api.js (Bearer fetch helpers), sidebar.js (nav + RBAC link)
├── kafka_apps/
│   ├── producer.py                # Generates simulated sensor events to Kafka
│   ├── consumer.py                # Consumes sensor_data topic and persists to MongoDB
│   ├── docker-compose.yml         # Standalone Kafka + producer + consumer stack
│   ├── Dockerfile.producer
│   ├── Dockerfile.consumer
│   └── requirements.txt
├── socket_server/
│   ├── server.py                  # Standalone TCP socket simulator (port 5050)
│   └── ss.Dockerfile
├── docs/
│   └── screenshots/               # UI screenshots, API/Kafka demos, and walkthrough demo.gif
├── docker-compose.yml             # Full stack: Kafka + Backend + Producer + Consumer
├── .env.example                   # Template for Docker Compose
├── .gitignore
└── .dockerignore
```

---

## Functionalities

### 1. Authentication & Role-Based Access Control (RBAC)
- **Signup & Login:** Users register with name, email, and password (hashed with **bcrypt**) and receive a signed **JWT Bearer token** via `POST /api/auth/token`.
- **Three-tier Role Hierarchy:**
  - `user` (level 0) — manage shipments, view device telemetry, view own account.
  - `admin` (level 1) — everything `user` can do, plus access `/api/auth/admin/overview` (summary counts, recent shipments, recent device events) and `/debug/db`.
  - `super_admin` (level 2) — everything `admin` can do, plus view the full user directory and promote/demote users between `user` and `admin`.
- **Configured Privileged Emails:** Controlled via `ADMIN_EMAILS` and `SUPER_ADMIN_EMAILS`. If `SUPER_ADMIN_EMAILS` is omitted, `ADMIN_EMAILS` defaults to `super_admin`.
- **Session Tracking:** Records `last_login_at` and `last_logout_at` timestamps in MongoDB.

### 2. Shipment Management
- Authenticated users can create shipments with:
  `shipmentNumber`, `containerNumber`, `routeDetails`, `goodsType`, `deviceId`, `expectedDeliveryDate`, `poNumber`, `deliveryNumber`, `ndcNumber`, `batchId`, `serialNumber`, and `description`.
- New shipments default to status `"pending"` with a `created_at` timestamp.
- Supports listing all shipments (newest first) and retrieving individual shipments by MongoDB `ObjectId`.

### 3. Device Telemetry & Monitoring
- **Kafka Pipeline Ingestion:** `kafka_apps/consumer.py` listens on topic `sensor_data` and inserts readings into MongoDB's `devices` collection.
- **HTTP Ingestion:** Devices or simulators can publish directly via `POST /api/device/publish` (authenticated) or `POST /api/device/{device_id}/publish`.
- **Normalization:** `GET /api/device/stream` normalizes legacy and nested `data` formats, handles seconds/milliseconds/ISO timestamps into UTC `datetime`, and returns the latest records sorted by `ts` descending.

### 4. Admin Portal
- Displays platform counts (`user_count`, `admin_count`, `super_admin_count`, `shipment_count`, `device_event_count`), recent 20 shipments, and recent 20 device readings.
- Allows `super_admin` users to inspect the user directory and promote/demote non-super-admin accounts. (Configured `ADMIN_EMAILS` accounts cannot be demoted through the UI.)

### 5. Frontend Pages
- `api.js` reads the JWT from `sessionStorage` or `localStorage`, attaches `Authorization: Bearer <token>`, and redirects to `login.html` on missing tokens or `401` responses.
- `sidebar.js` handles collapsible sidebar persistence and automatically shows/hides the Admin navigation link based on `/api/auth/me`.

---

## Kafka Integration

The project runs **Apache Kafka 3.6.0 (`bitnamilegacy/kafka:3.6.0`)** in **KRaft mode** (no ZooKeeper required).

### Broker Configuration (`docker-compose.yml`)
- **Listeners:** `PLAINTEXT://:9092` (brokers/clients), `CONTROLLER://:9093` (KRaft quorum controller).
- **Advertised Listener:** `PLAINTEXT://kafka:9092` (internal Docker network hostname).
- **Topic:** `sensor_data` (1 partition, replication factor 1), created automatically on startup with `kafka-topics.sh --create --if-not-exists`.
- **Memory Tuning:** `KAFKA_HEAP_OPTS="-Xmx256m -Xms256m"`.
- **Healthcheck:** Runs `kafka-topics.sh --list` every 10 seconds. Both `backend`, `producer`, and `consumer` wait until `kafka` is healthy.

### Producer (`kafka_apps/producer.py`)
- Connects to `KAFKA_BROKER` (defaults to `kafka:9092`).
- Every **10 seconds**, generates a simulated sensor JSON event with distinct origin/destination routes (`Newyork,USA`, `Chennai, India`, `Bengaluru, India`, `London,UK`) and publishes it to `sensor_data`:

```json
{
  "Battery_Level": 3.82,
  "Device_ID": 1154,
  "First_Sensor_temperature": 24.5,
  "Humidity": 58.3,
  "Route_From": "Chennai, India",
  "Route_To": "London,UK",
  "Timestamp": 1735500000.123,
  "ts": 1735500000.123
}
```

### Consumer (`kafka_apps/consumer.py`)
- Subscribes to `sensor_data` on `KAFKA_BROKER`.
- **Requires `MONGO_URL`** to be set in the environment—exits immediately with a `RuntimeError` if missing.
- Connects to MongoDB (`DB_NAME`, default `scmxpertlite`) and writes to the `devices` collection with automatic reconnect/retry (5-second backoff on `PyMongoError`).
- Normalizes incoming payloads:
  - Copies `Humidity` (or `humidity`) from nested `data` to the top level if missing.
  - Ensures both `Timestamp` and `ts` are populated (falling back to current `time.time()` if absent).

> **Note:** `backend/app/kafka.py` is currently a lightweight startup/shutdown stub (`KafkaProducerStub`). The live Kafka producer and consumer run in the dedicated `kafka_apps/` containers.

---

## API Reference

### Health, Profile & Debug
| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/health` | Public | Liveness check (`{"status": "ok"}`) |
| `GET` | `/debug/db` | `admin`+ | Pings MongoDB |
| `GET` | `/api/profile` | Bearer JWT | Returns current user `id`, `email`, and `role` |
| `GET` | `/api/admin-only` | `admin`+ | Role check endpoint |

### Authentication (`/api/auth`)
| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/signup` | Public | Register a new user (`name`, `email`, `password`) |
| `POST` | `/api/auth/token` | Public | OAuth2 form login (`username`=email, `password`) → returns JWT |
| `GET` | `/api/auth/me` | Bearer JWT | Fetch current user profile |
| `POST` | `/api/auth/logout` | Bearer JWT | Record `last_logout_at` timestamp |
| `GET` | `/api/auth/admin/overview` | `admin`+ | Summary stats, recent shipments/devices, and user directory (`super_admin` only) |
| `POST` | `/api/auth/admin/users/{user_id}/role` | `super_admin` | Update user role (`"user"` or `"admin"`) |

### Shipments (`/api/shipments`)
| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/shipments/` | Bearer JWT | Create a new shipment |
| `GET` | `/api/shipments/` | Bearer JWT | List all shipments (sorted by `created_at` desc) |
| `GET` | `/api/shipments/{id}` | Bearer JWT | Get a single shipment by ObjectId |

### Device Telemetry (`/api/device`)
| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/device/publish` | Bearer JWT | Publish telemetry payload tagged with `published_by` |
| `POST` | `/api/device/{device_id}/publish` | Public | Publish telemetry payload directly from a device/simulator |
| `GET` | `/api/device/stream?limit=50` | Bearer JWT | Return latest normalized device records sorted by `ts` desc |

Interactive OpenAPI documentation is available at `http://localhost:8000/docs` when the backend is running.

---

## MongoDB Collections & Indexes

Indexes are created automatically during FastAPI startup (`app/db.py:ensure_indexes`):

| Collection | Indexes |
| --- | --- |
| `users` | `email` (unique) |
| `shipments` | `shipmentNumber` (unique), `deviceId` |
| `devices` | `deviceId`, `ts` |

---

## Environment Variables

Copy `.env.example` to `.env` (for Docker Compose) and `backend/.env.example` to `backend/.env` (for running FastAPI locally).

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `MONGO_URL` | Yes | — | MongoDB connection string (e.g., MongoDB Atlas `mongodb+srv://...`) |
| `DB_NAME` | Yes | `scmxpertlite` | Target MongoDB database name |
| `JWT_SECRET` | Yes | — | Strong random secret used to sign JWTs |
| `JWT_ALGORITHM` | No | `HS256` | JWT signing algorithm |
| `JWT_EXP_SECONDS` | No | `3600` | Token lifetime in seconds |
| `ADMIN_EMAILS` | Yes | — | Set of admin emails, e.g. `{"admin@example.com"}` |
| `SUPER_ADMIN_EMAILS` | No | Same as `ADMIN_EMAILS` | Set of super admin emails |
| `CORS_ORIGIN` | No | `http://localhost:3000` | Allowed origin when `DEV_ALLOW_ALL_ORIGINS=false` |
| `DEV_ALLOW_ALL_ORIGINS` | No | `false` | Set `true` to allow all CORS origins in local dev |
| `KAFKA_BROKER` | No | `kafka:9092` | Kafka bootstrap server address |
| `FRONTEND_DIR` | No | Auto-detected | Override path to `frontend/` directory |
| `APP_HOST` | No | `0.0.0.0` | Host when running `python -m app.main` |
| `APP_PORT` | No | `8000` | Port when running `python -m app.main` |

Generate a strong `JWT_SECRET` with:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

---

## How to Run

### Prerequisites
- **Docker Desktop** (running with WSL 2 backend on Windows) for Option A / C
- **Python 3.10+** (for local runs or utility scripts)
- A **MongoDB Atlas** cluster (or local MongoDB instance)

### Step 1: Configure Environment Files

Create both `.env` (used by Docker Compose) and `backend/.env` (used for local Python runs):

```powershell
Copy-Item .env.example .env
Copy-Item backend/.env.example backend/.env
```

*(On Command Prompt: `copy .env.example .env` and `copy backend\.env.example backend\.env`.)*

Fill in your `MONGO_URL`, generated `JWT_SECRET`, and `ADMIN_EMAILS` / `SUPER_ADMIN_EMAILS`.

---

### Option A: Full Stack with Docker Compose (Recommended)

Starts **Kafka**, **Backend**, **Kafka Producer**, and **Kafka Consumer**:

```bash
docker compose up --build
```

- Web UI: `http://localhost:8000`
- Health check: `http://localhost:8000/health`
- Swagger API docs: `http://localhost:8000/docs`
- Kafka broker: `localhost:9092`

Stop all services with:

```bash
docker compose down
```

### Option B: Run the Backend Locally (without Docker)

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

This reads `backend/.env` automatically and serves the frontend from `../frontend`.

### Option C: Run Only Kafka Services

If you run the backend locally but want Kafka, the producer, and the consumer in Docker:

```bash
cd kafka_apps
docker compose up --build
```

*(Uses `../.env` for the consumer's `MONGO_URL` and `DB_NAME`.)*

---

### Utility & Simulator Scripts

- **HTTP Device Simulator** (posts telemetry directly to the backend API):
  ```bash
  API_BASE=http://localhost:8000/api python backend/app/device_simulator.py --device DEV001 --interval 2
  ```
- **Standalone TCP Socket Server** (emits JSON sensor events on port `5050`):
  ```bash
  python socket_server/server.py
  ```
- **Humidity Backfill Script** (copies or synthesizes `Humidity` for older device records):
  ```bash
  python backend/device_humidity.py
  ```
- **Timestamp Backfill Script** (ensures `ts` and `Timestamp` exist on older device records):
  ```bash
  python backend/device_timestamps.py
  ```

---

## Building the Backend Image Standalone

Because `backend/Dockerfile` copies both `backend/` and `frontend/`, build it with the **repository root** as the build context:

```bash
docker build -f backend/Dockerfile -t <your-dockerhub-user>/<repo>:<tag> .
```

Run it with runtime environment injection (`.env` is never baked into the image):

```bash
docker run -p 8000:8000 --env-file .env <your-dockerhub-user>/<repo>:<tag>
```

---

## Security Notes

- `.env` and `.env.*` are excluded via `.gitignore` and `.dockerignore` (only `.env.example` templates are tracked).
- Never bake `.env` into Docker images or hardcode credentials in `docker-compose.yml` or source files.
- Rotate `MONGO_URL` and `JWT_SECRET` immediately if they are ever exposed; rotating `JWT_SECRET` invalidates existing login tokens.
- On MongoDB Atlas, use least-privilege database user roles and restrict **Network Access** IPs instead of `0.0.0.0/0` for production deployments.
- For production, set `DEV_ALLOW_ALL_ORIGINS=false` and configure `CORS_ORIGIN` to your exact frontend domain.

---

## Troubleshooting

| Issue | Fix |
| --- | --- |
| `open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified` | Start **Docker Desktop** and wait until the engine status is **Running** (`docker info`). |
| `Conflict. The container name "/kafka" is already in use` | Remove old containers with `docker rm -f kafka backend kafka-producer kafka-consumer`, then run `docker compose up`. |
| `RuntimeError: MONGO_URL environment variable is required` | Set `MONGO_URL` in `.env` (Docker Compose) or `backend/.env` (local run). |
| `401 Could not validate credentials` after restarting | `JWT_SECRET` changed—log out and sign in again to obtain a fresh token. |
| MongoDB connection / auth failure | Confirm the password matches MongoDB Atlas → **Database Access**, URL-encode special characters (`@`, `:`, `/`, `?`), and verify your IP is allowed under **Network Access**. |
