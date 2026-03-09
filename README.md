# mono-crud-polyglot-mini

A minimal polyglot monorepo with two CRUD services (Python + TypeScript) sharing a single Postgres instance.

## Services

| Service | Port | Language   | Framework | Database   |
|---------|------|------------|-----------|------------|
| fastapi | 9130 | Python     | FastAPI   | fastapi_db |
| express | 9131 | TypeScript | Express   | express_db |

## Usage

```bash
docker compose up --build
```

### Health checks

```bash
curl http://localhost:9130/health  # fastapi
curl http://localhost:9131/health  # express
```

## Structure

```
mono-crud-polyglot-mini/
├── docker-compose.yml
├── init-db.sh
├── fastapi/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── src/
└── express/
    ├── Dockerfile
    ├── package.json
    ├── tsconfig.json
    ├── prisma/
    └── src/
```
