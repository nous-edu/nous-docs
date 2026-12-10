# 08 · Despliegue

## Entornos

| Entorno | Rama | Base de datos | Se despliega |
|---------|------|---------------|--------------|
| **Local** | tu rama | Docker (postgres) | `docker compose` |
| **Staging** | `develop` | Neon, rama `staging` | Automático al mergear en `develop` |
| **Producción** | `main` | Neon, rama `production` | Automático al mergear el release en `main` |

## Plataformas (todas con plan gratuito)

```mermaid
flowchart LR
  GH[GitHub<br/>develop / main] -- auto-deploy --> R
  subgraph R[Render]
    W[rumbo-web<br/>Docker]
    C[rumbo-api-core<br/>Docker]
    J[rumbo-recommender<br/>Docker]
    N[rumbo-notifications<br/>Docker]
  end
  C --> NEON[(Neon PostgreSQL)]
  J --> NEON
  N --> CL[Cloudinary]
  N --> RS[Resend]
```

- **Render**: cada repo tiene un `Dockerfile`; en Render se crea un *Web Service* por repo y entorno,
  conectado a la organización de GitHub (instalar la GitHub App de Render en la org, solo para estos repos).
  - Staging: *Branch* `develop`. Producción: *Branch* `main`. *Auto-Deploy*: activado.
  - *Health check path*: `/health` (api-core, notifications), `/actuator/health` (recommender), `/` (web).
  - En el plan Free los servicios se duermen tras 15 min sin tráfico (el primer request tarda ~1 min). Antes de una demo, ábrelos todos 2 minutos antes.
- **Neon**: un proyecto con dos ramas (`staging`, `production`). Esquemas `core` y `recommender`.
- **Cloudinary** y **Resend**: una cuenta del equipo; las llaves solo en Render.

> Alternativa: Azure for Students (App Service para .NET, Container Apps para el resto).
> Si se cambia de plataforma, se registra con un ADR.

## Variables de entorno

| Variable | Servicios | Ejemplo / descripción |
|----------|-----------|-----------------------|
| `JWT_SECRET` | api-core, recommender, notifications | Cadena aleatoria de 64+ caracteres, **igual en los tres** |
| `JWT_ISSUER` | api-core, recommender, notifications | `rumbo-api-core` |
| `INTERNAL_API_KEY` | api-core, notifications | Llave para llamadas internas |
| `DATABASE_URL` / `ConnectionStrings__Default` | api-core, recommender | Cadena de conexión de Neon |
| `WEB_URL` | todos los backends | URL del frontend (CORS) |
| `CORE_API_URL` | recommender, web | URL de api-core |
| `NOTIFICATIONS_URL` | api-core, web | URL de notifications |
| `NEXT_PUBLIC_API_URL` | web | URL pública de api-core |
| `NEXT_PUBLIC_RECOMMENDER_URL` | web | URL pública de recommender |
| `NEXT_PUBLIC_NOTIFICATIONS_URL` | web | URL pública de notifications |
| `CLOUDINARY_URL` | notifications | `cloudinary://key:secret@cloud` |
| `RESEND_API_KEY`, `MAIL_FROM` | notifications | Llave y remitente |

**Reglas**: los secretos viven en Render (y en el `.env` local de cada uno, que está en `.gitignore`).
Se comparten por un canal privado, nunca en issues, PRs, commits ni capturas.

## URLs

| Servicio | Staging | Producción |
|----------|---------|------------|
| web | _pendiente_ | _pendiente_ |
| api-core | _pendiente_ | _pendiente_ |
| recommender | _pendiente_ | _pendiente_ |
| notifications | _pendiente_ | _pendiente_ |

## Checklist de release a producción
1. Todo lo del sprint en *Hecho* y probado en staging por el QA del sprint.
2. PR `develop → main` (`release: sprint N`) aprobado por un maintainer en **cada repo con cambios**.
3. Migraciones revisadas (no borran datos de producción).
4. Merge → Render despliega → probar el flujo completo (prueba de humo).
5. `gh release create v0.N.0 --generate-notes` en cada repo.
6. Si algo falla: en Render → *Rollback* al deploy anterior, y abrir `hotfix/*`.
