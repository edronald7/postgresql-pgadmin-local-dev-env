# PostgreSQL 17 — Servidor de Desarrollo Local

> Read this document in English: [readme.md](readme.md)

Entorno de desarrollo local con Docker Compose que incluye el motor de base de datos PostgreSQL y el cliente web pgAdmin 4.

## Versiones

| Componente  | Versión |
|-------------|---------|
| PostgreSQL  | 17      |
| pgAdmin 4   | 9.15    |

## Accesos

| Servicio    | URL / Host          | Usuario          | Contraseña |
|-------------|---------------------|------------------|------------|
| PostgreSQL  | `localhost:5432`    | `postgres`       | `123456`   |
| pgAdmin 4   | http://localhost:5050 | `admin@admin.com` | `123456`  |

## Estructura del proyecto

```
postgresql-17/
├── docker-compose.yml   # Definición de servicios
├── .env                 # Variables de entorno (no se sube al repo)
├── .env.example         # Plantilla de variables de entorno
├── .gitignore
├── readme.md        # Documentación en inglés (por defecto)
└── readme_es.md     # Documentación en español
```

## Requisitos

- [Docker](https://docs.docker.com/get-docker/) 24+
- [Docker Compose](https://docs.docker.com/compose/) v2+

## Uso

### Levantar los servicios

```bash
docker compose up -d
```

### Ver logs

```bash
# Todos los servicios
docker compose logs -f

# Solo PostgreSQL
docker compose logs -f postgres

# Solo pgAdmin
docker compose logs -f pgadmin
```

### Detener los servicios

```bash
docker compose down
```

### Detener y eliminar volúmenes (borra todos los datos)

```bash
docker compose down -v
```

## Persistencia de datos

Los datos se almacenan en volúmenes Docker nombrados y persisten entre reinicios:

| Volumen         | Contenido                  |
|-----------------|----------------------------|
| `postgres_data` | Bases de datos de PostgreSQL |
| `pgadmin_data`  | Configuración de pgAdmin   |

## Variables de entorno

Las credenciales se gestionan mediante el archivo `.env`. Copia `.env.example` y ajusta los valores:

```bash
cp .env.example .env
```

| Variable                  | Descripción                        |
|---------------------------|------------------------------------|
| `POSTGRES_USER`           | Usuario administrador de PostgreSQL |
| `POSTGRES_PASSWORD`       | Contraseña del usuario             |
| `POSTGRES_DB`             | Base de datos por defecto          |
| `PGADMIN_DEFAULT_EMAIL`   | Email de acceso a pgAdmin          |
| `PGADMIN_DEFAULT_PASSWORD`| Contraseña de acceso a pgAdmin     |

> El archivo `.env` está excluido del repositorio por `.gitignore` para proteger las credenciales.

## Conectar pgAdmin al servidor PostgreSQL

Al abrir pgAdmin por primera vez en http://localhost:5050, debes registrar el servidor manualmente.

> **Importante:** dentro de la red Docker, los contenedores no se comunican por `localhost` sino por el **nombre del servicio** definido en el `docker-compose.yml`. Usar `localhost` o `127.0.0.1` provocará un error de conexión rechazada.

Pasos: clic en **Add New Server** → pestaña **General** → ponle un nombre → pestaña **Connection** → ingresa:

| Campo                | Valor      |
|----------------------|------------|
| **Host name/address**| `postgres` |
| **Port**             | `5432`     |
| **Username**         | `postgres` |
| **Password**         | `123456`   |
