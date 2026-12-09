# Adore-Creature-Database

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-db2777?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-4f46e5?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-16a34a?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0f766e?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-9333ea?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

Adore‑Creature‑Database is a modular, high‑performance data store designed for the collection, organization, and analysis of digital creature assets. Whether you are a game developer, a digital artist, or a hobbyist curating an extensive library of creature models, textures, and metadata, this repository provides a fully‑featured backend that is both scalable and easy to integrate.

---

## Overview

In contemporary digital media, the sheer volume of creature assets—ranging from 3D models and rig configurations to high‑resolution textures and animation rigs—has grown beyond the capacity of ad‑hoc spreadsheets or simple file‑based catalogs. Adore‑Creature‑Database solves this problem by offering a relational schema that captures the essential relationships between creatures, their components, and the workflows that produce them. Built on top of PostgreSQL for durability and SQLite for lightweight experimentation, the system exposes a clean RESTful API and a GraphQL endpoint to accommodate a wide range of client applications.

The core philosophy of the project is *extensibility*. The database schema is intentionally generic, allowing users to add custom fields or entirely new tables without breaking existing code. At the same time, the API layer contains a set of “ready‑to‑use” endpoints for common tasks such as uploading new models, querying by rarity or origin, and generating export bundles for game engines.

Key design goals:

* **Performance** – Index‑driven queries, batched writes, and connection pooling keep latency low even for thousands of entries.
* **Data Integrity** – Foreign‑key constraints, JSON schema validation, and transactional operations protect against accidental corruption.
* **Ease of Use** – A Docker Compose stack, clear documentation, and example scripts let teams spin up a new instance in minutes.
* **Community‑First** – The repository is open‑source with an active issue tracker, pull‑request workflow, and a set of contribution guidelines.

---

## Key Features

- **Schema‑First Development** – The entire data model is defined in SQL files and auto‑generated into Python ORM classes using SQLAlchemy.
- **Multi‑Format Asset Support** – Models (.fbx, .obj, .blend), textures (.png, .tga, .exr), and animation rigs (.bvh, .anim) are all tracked with versioning and checksum validation.
- **Tagging & Metadata** – Creatures can be annotated with arbitrary tags (e.g., “flying”, “mythic”, “low‑poly”) and detailed JSON metadata (e.g., material properties, physics attributes).
- **Bulk Import/Export** – CLI tools allow importing from CSV, JSON, or ZIP archives, and exporting selected subsets as ready‑to‑use bundles for Unity, Unreal, or custom engines.
- **Version Control Integration** – Git hooks and a lightweight Git‑LFS wrapper ensure that large binary assets are stored efficiently while maintaining a clean commit history.
- **Search & Filtering** – Full‑text search on creature names and descriptions, combined with advanced filtering by tag, owner, or creation date.
- **Audit Trail** – Every create, update, or delete operation is logged with user identity, timestamp, and the exact SQL statement executed.
- **Scalable Deployment** – Docker Compose for local development; Kubernetes manifests for production; optional Redis cache for hot queries.
- **Extensible API** – The REST API is built on FastAPI, providing automatic OpenAPI documentation, while GraphQL exposes a flexible query language for complex data retrieval.
- **Security & Permissions** – Role‑based access control (RBAC) protects sensitive operations; JWT authentication is used for stateless API sessions.
- **Testing Suite** – Comprehensive unit and integration tests with coverage reports; CI pipeline runs tests on every push.

---

## Configuration

The application is intentionally configuration‑driven. All settings are defined in `config.yaml`, which is automatically loaded by the `adore_creature` package. Below is a breakdown of the most important configuration options.

```yaml
# config.yaml

database:
 type: postgres # Options: postgres, sqlite
 host: localhost
 port: 5432
 user: adore_user
 password: secure_password
 dbname: adore_db
 pool_size: 20
 max_overflow: 10

api:
 host: 0.0.0.0
 port: 8000
 debug: true
 rate_limit: 1000 # Requests per minute per IP

auth:
 jwt_secret: "super_secret_key"
 token_expiry: 3600 # seconds
 refresh_expiry: 86400

storage:
 type: local # Options: local, s3
 local_path: "./assets"
 s3_bucket: "adore-creatures"
 s3_region: "us-west-2"
 s3_access_key: "AKIA..."
 s3_secret_key: "SECRET..."

logging:
 level: INFO
 format: "%(asctime)s - %(levelname)s - %(message)s"
```

### Environment Variable Overrides

For security and flexibility, most of the above settings can be overridden with environment variables prefixed with `ADORE_`. For example:

```
export ADORE_DATABASE_HOST=postgres.example.com
export ADORE_API_DEBUG=false
```

The application will automatically pick up these values at startup.

---

## Usage

Below is a step‑by‑step guide to getting the project up and running locally, adding your first creature, and using the API to retrieve data.

### 1. Prerequisites

- Docker and Docker Compose installed (≥ 1.29)
- Python 3.10+ (for local development outside Docker)
- (Optional) `git` for version control

### 2. Clone the Repository

```bash
git clone https://github.com/your-org/Adore-Creature-Database.git
cd Adore-Creature-Database
```

### 3. Spin Up the Stack

The repository includes a ready‑made Docker Compose file that sets up PostgreSQL, Redis, and the API server.

```bash
docker compose up -d
```

Once the containers are running, you can view the API documentation at `http://localhost:8000/docs`.

### 4. Create an Admin User

The first time the API starts, it will create a default admin user. You can also create users via the CLI:

```bash
python -m adore_creature.cli create_user --email admin@example.com --role admin
```

A password will be generated and printed to the console. Store it securely.

### 5. Upload a Creature

#### 5.1. Prepare Your Assets

Create a folder containing:

- `model.fbx` (or `obj`, `blend`)
- `texture.png`
- `rig.bvh`

Optionally, create a `metadata.json` file with any additional information you wish to store.

#### 5.2. Use the CLI Tool

```bash
python -m adore_creature.cli import_assets \
 --name "Elder Dragon" \
 --tags "mythic,flying,fire" \
 --owner "alice" \
 --assets ./elder_dragon/
```

The CLI will:

1. Validate file checksums.
2. Upload binaries to the configured storage backend.
3. Insert a record into the database.
4. Return the unique creature ID.

### 6. Querying Data

#### 6.1. REST API

```http
GET /api/v1/creatures?tags=mythic,flying
```

Response:

```json
{
 "count": 3,
 "results": [
    {
      "id": 42,
      "name": "Elder Dragon",
      "tags": ["mythic", "flying", "fire"],
      "owner": "alice",
      "created_at": "2024-11-01T12:34:56Z",
      "metadata": {...}
    },
    ...
 ]
}
```

#### 6.2. GraphQL

```graphql
query {
 creature(id: 42) {
    name
    tags
    owner
    assets {
      type
      url
    }
 }
}
```

### 7. Exporting Assets

To create a ready‑to‑use bundle for a game engine, run:

```bash
python -m adore_creature.cli export_bundle --id 42 --format unity
```

The bundle will be placed in `./exports/` and will contain:

- A folder structure matching Unity’s asset layout.
- A `metadata.json` file with all creature attributes.
- A `README.md` detailing the asset usage.

---

## Troubleshooting

Below are common issues you might encounter and how to resolve them.

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Docker Compose fails to start | Port conflict on 5432 or 8000 | Stop any process using those ports or change `docker-compose.yml` ports. |
| API returns `401 Unauthorized` | JWT token expired or missing | Re‑authenticate or refresh token; verify `ADORE_AUTH_JWT_SECRET`. |
| Asset upload fails with checksum mismatch | File corrupted during transfer | Re‑upload the asset; ensure the local file matches the original. |
| Database migrations fail | Existing schema incompatible with new version | Run `alembic upgrade head` manually or drop the database and re‑create. |
| Search results empty | Full‑text index not built | Run `python -m adore_creature.cli rebuild_index`. |
| Rate‑limit errors | Too many requests from a single IP | Increase `api.rate_limit` or use a proxy. |
| Storage backend errors | S3 credentials incorrect | Verify `s3_access_key` and `s3_secret_key`; ensure the bucket exists. |
| Logs show `DEBUG` level only | Logging not configured | Set `logging.level` to `INFO` or `ERROR`. |

If none of the above solutions resolve your issue, open an issue on GitHub and include the relevant logs, environment details, and steps to reproduce.

---
