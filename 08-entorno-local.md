# 08 · Entorno local

## Requisitos

| Todos | C# | Node | Java |
|-------|----|------|------|
| Git, Docker Desktop / Docker Engine, GitHub CLI (`gh`) | .NET SDK 10 | Node.js 24 LTS (con `nvm`) | JDK 21 (Temurin) |

## 1. Clonar todos los repos uno al lado del otro

```bash
mkdir nous && cd nous
for r in nous-docs nous-infra nous-api-core nous-web nous-notifications nous-recommender; do
  gh repo clone nous-edu/$r
done
```

Queda así (Docker Compose depende de esta estructura):
```
nous/
├── nous-infra/          ← aquí está docker-compose.yml
├── nous-api-core/
├── nous-web/
├── nous-notifications/
├── nous-recommender/
└── nous-docs/
```

## 2. Variables de entorno

```bash
cd nous-infra
cp .env.example .env      # pide los valores reales en el canal privado del equipo, nunca por GitHub
```

## 3. Levantar

> **Atajo:** desde `nous-infra`, `make up` hace lo de la opción A, `make todo` lo de la opción B y `make help` muestra el resto.

**Opción A — solo dependencias** (lo normal mientras desarrollas tu servicio con tu IDE):
```bash
docker compose up -d postgres azurite    # PostgreSQL + emulador de Azure Blob Storage
```

> En local **no** se usa Azure: PostgreSQL corre en Docker y Azurite imita Blob Storage.
> Gracias a la arquitectura hexagonal, el código es el mismo; solo cambia la configuración.

**Opción B — todo el sistema** (para probar integración):
```bash
docker compose --profile all up -d --build
```

| Servicio | URL |
|----------|-----|
| Web | http://localhost:3000 |
| api-core (Swagger) | http://localhost:5080/swagger |
| recommender | http://localhost:8081/actuator/health |
| notifications | http://localhost:3001/health |
| PostgreSQL | `localhost:5433` (dentro de Compose: `postgres:5432`) · usuario/clave en `.env` |
| Azurite (Blob) | `http://localhost:10000/devstoreaccount1` |

## 4. Correr tu servicio desde el IDE

| Repo | Comando |
|------|---------|
| nous-api-core | `dotnet run --project src/Nous.Adapters.WebApi` |
| nous-web | `npm install && npm run dev` |
| nous-notifications | `npm install && npm run dev` |
| nous-recommender | `./mvnw spring-boot:run` |

Cada repo tiene su propio `README.md` con los detalles y su `.env.example`.

## Problemas comunes
- **Puerto ocupado**: `docker ps` y detén el contenedor viejo, o cambia el puerto en `.env`.
- **Migraciones**: api-core aplica migraciones al iniciar en Development; recommender con Flyway al iniciar.
- **CORS**: los backends permiten el origen de `WEB_URL` (`http://localhost:3000` en local).
