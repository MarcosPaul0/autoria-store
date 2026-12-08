# Autoria Store

Monorepo da loja Autoria.

| Pasta       | Descrição                                   | Stack                                  |
| ----------- | ------------------------------------------- | -------------------------------------- |
| `apps/web`  | Front-end da loja (antigo `autoria-app`)    | TanStack Start, React, Tailwind, pnpm  |
| `apps/api`  | API da loja (antigo `store-api`)            | .NET / ASP.NET Core, PostgreSQL, MinIO |

## Desenvolvimento

### Web

```bash
cd apps/web
cp .env.example .env
pnpm install
pnpm dev            # http://localhost:8080
```

### API

```bash
cd apps/api
cp src/API/.env.example src/API/.env
docker network create user-crud-app-network   # apenas na primeira vez
docker compose up -d                          # API em http://localhost:8082
```

Mais detalhes em [`apps/web/README.md`](apps/web/README.md).
