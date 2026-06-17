# PostgreSQL 17 — Local Development Server

> También puedes leer este documento en español: [readme_es.md](readme_es.md)

Local development environment with Docker Compose including the PostgreSQL database engine and the pgAdmin 4 web client.

## Versions

| Component  | Version |
|------------|---------|
| PostgreSQL | 17      |
| pgAdmin 4  | 9.15    |

## Access

| Service    | URL / Host             | Username          | Password |
|------------|------------------------|-------------------|----------|
| PostgreSQL | `localhost:5432`       | `postgres`        | `123456` |
| pgAdmin 4  | http://localhost:5050  | `admin@admin.com` | `123456` |

## Project Structure

```
postgresql-17/
├── docker-compose.yml   # Service definitions
├── .env                 # Environment variables (not committed to repo)
├── .env.example         # Environment variables template
├── .gitignore
├── readme.md            # Documentation in English (default)
└── readme_es.md         # Documentation in Spanish
```

## Requirements

- [Docker](https://docs.docker.com/get-docker/) 24+
- [Docker Compose](https://docs.docker.com/compose/) v2+

## Usage

### Start the services

```bash
docker compose up -d
```

### View logs

```bash
# All services
docker compose logs -f

# PostgreSQL only
docker compose logs -f postgres

# pgAdmin only
docker compose logs -f pgadmin
```

### Stop the services

```bash
docker compose down
```

### Stop and remove volumes (deletes all data)

```bash
docker compose down -v
```

## Data Persistence

Data is stored in named Docker volumes and persists across restarts:

| Volume          | Contents                    |
|-----------------|-----------------------------|
| `postgres_data` | PostgreSQL databases        |
| `pgadmin_data`  | pgAdmin configuration       |

## Environment Variables

Credentials are managed through the `.env` file. Copy `.env.example` and adjust the values:

```bash
cp .env.example .env
```

| Variable                   | Description                         |
|----------------------------|-------------------------------------|
| `POSTGRES_USER`            | PostgreSQL admin user               |
| `POSTGRES_PASSWORD`        | User password                       |
| `POSTGRES_DB`              | Default database                    |
| `PGADMIN_DEFAULT_EMAIL`    | pgAdmin login email                 |
| `PGADMIN_DEFAULT_PASSWORD` | pgAdmin login password              |

> The `.env` file is excluded from the repository by `.gitignore` to protect credentials.

## Connecting pgAdmin to the PostgreSQL Server

When opening pgAdmin for the first time at http://localhost:5050, you must register the server manually.

> **Important:** Inside the Docker network, containers do not communicate via `localhost` but through the **service name** defined in `docker-compose.yml`. Using `localhost` or `127.0.0.1` will result in a connection refused error.

Steps: click **Add New Server** → **General** tab → enter a name → **Connection** tab → fill in:

| Field                | Value      |
|----------------------|------------|
| **Host name/address**| `postgres` |
| **Port**             | `5432`     |
| **Username**         | `postgres` |
| **Password**         | `123456`   |
