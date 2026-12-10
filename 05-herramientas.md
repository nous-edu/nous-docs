# 05 · Herramientas

## GitHub (centro de todo)

| Herramienta | Para qué la usamos | Dónde |
|-------------|--------------------|-------|
| **Organization + Teams** | Agrupar repos y dar permisos por equipo (`maintainers`, `dotnet`, `node`, `java`) | github.com/rumbo-edu |
| **Projects** | Tablero Kanban tipo Trello con todos los issues de todos los repos, vistas por sprint y roadmap | Pestaña *Projects* de la org |
| **Issues + plantillas** | Cada tarea, historia o bug | Cada repo |
| **Milestones** | Un milestone por sprint | Cada repo |
| **Labels** | Tipo y prioridad | Cada repo |
| **Pull Requests + CODEOWNERS** | Revisión de código obligatoria; CODEOWNERS asigna al equipo dueño | Cada repo |
| **Actions** | CI: compilar, lint y pruebas en cada PR | `.github/workflows/` |
| **Dependabot** | PRs automáticos para actualizar dependencias | `.github/dependabot.yml` |
| **Discussions** | Ideas nuevas, preguntas, anuncios | rumbo-docs → *Discussions* |
| **Releases** | Versión al final de cada sprint | Cada repo |
| **Codespaces** (opcional) | Entorno de desarrollo en la nube si un PC no da | Botón *Code → Codespaces* |

### Plan de GitHub y beneficios de estudiante

- La organización usa el plan **Free**: repos privados ilimitados, Projects, Actions (2.000 min/mes para privados).
- **Limitación**: en el plan Free, los repos **privados** no permiten *protección de ramas*
  (exigir PR y aprobación para `main`/`develop`). Hasta tenerla, la regla se cumple por acuerdo del equipo.
- **Solución gratuita**: solicitar **GitHub Team para la organización** con GitHub Education
  (https://education.github.com → *GitHub Global Campus* → beneficios para organizaciones/clubes)
  y cada integrante solicitar el **GitHub Student Developer Pack** (Copilot, créditos en la nube, dominio gratis).
  Cuando la org tenga Team, vuelve a ejecutar `scripts/setup-github.sh` y protegerá las ramas.

## Comunicación y diseño

| Herramienta | Uso |
|-------------|-----|
| **Discord** (o Slack) | Canales: `#general`, `#daily`, `#backend-dotnet`, `#frontend`, `#java`, `#deploys`, `#github` (notificaciones con la integración de GitHub) |
| **Google Meet / Discord voz** | Planeación, daily, demo y retro |
| **Figma** | Wireframes y diseño de UI. Enlace: _pegar aquí_ |
| **Mermaid** | Diagramas dentro del Markdown (GitHub los dibuja solo) |
| **draw.io / Excalidraw** | Diagramas más libres, exportados como `.svg` a `rumbo-docs/diagramas/` |

## Desarrollo

| Herramienta | Uso |
|-------------|-----|
| **VS Code** / **Rider** / **IntelliJ IDEA Community** | Editores (Rider e IntelliJ Ultimate son gratis con licencia de estudiante JetBrains) |
| **Docker + Docker Compose** | Levantar PostgreSQL y todos los servicios en local |
| **Swagger / OpenAPI** | Documentación viva de cada API |
| **Bruno** (o Postman) | Colecciones de pruebas de API. Bruno guarda las colecciones como archivos → se versionan en git |
| **DBeaver / pgAdmin / DataGrip** | Ver la base de datos |
| **GitHub Copilot** | Gratis con el Student Pack |

## Nube (despliegue)

| Servicio | Uso | Costo |
|----------|-----|-------|
| **Render** | APIs (.NET, Java, Node) y frontend como servicios Docker | Free (duermen tras 15 min sin uso) |
| **Neon** | PostgreSQL administrado con ramas (staging/production) | Free |
| **Cloudinary** | Logos e imágenes de universidades | Free |
| **Resend** o **Brevo** | Envío de correos | Free |
| **Namecheap / .me** | Dominio gratis 1 año con el Student Pack | Free |
| Alternativa: **Azure for Students** | USD 100 de crédito; App Service encaja muy bien con .NET | Créditos |

Detalle en [08-despliegue.md](08-despliegue.md).
