# LedgerOptima-Transaction-Mesh-Enterprise-Telemetry-Portal-
# LedgerOptima Transaction Mesh

LedgerOptima is a high-throughput, distributed financial telemetry mesh designed to ingest, serialize, and parse transaction signals from multi-tenant merchant checkout integrations. Built for scale, it handles continuous transaction streams while exposing real-time metrics for observability.

### Tech Stack
* **Backend:** Python 3, FastAPI, SQLAlchemy
* **Database:** PostgreSQL
* **Observability:** Prometheus, Grafana
* **Infrastructure:** Docker, Docker Compose

### Quick Start (Docker)
1. Clone the repository.
2. Run `docker-compose up --build -d`
3. Access the services:
   * **API Docs (Swagger UI):** `http://localhost:8000/docs`
   * **Prometheus Metrics:** `http://localhost:9090`
   * **Grafana Dashboard:** `http://localhost:3000` (Login: `admin` / `admin`)
