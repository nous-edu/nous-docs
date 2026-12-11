# 04 · Equipo y responsabilidades

> Reemplaza `Integrante N` y `@usuario` con los datos reales (issue de Sprint 0).

## Distribución

| Código | Integrante | Stack | Repo principal | Equipo GitHub |
|--------|-----------|-------|----------------|---------------|
| **CS-1** | Integrante 1 · @usuario | C# | rumbo-api-core + rumbo-infra | `dotnet`, `maintainers` |
| **CS-2** | Integrante 2 · @usuario | C# | rumbo-api-core | `dotnet` |
| **CS-3** | Integrante 3 · @usuario | C# | rumbo-api-core | `dotnet` |
| **ND-1** | Integrante 4 · @usuario | Node | rumbo-web | `node` |
| **ND-2** | Integrante 5 · @usuario | Node | rumbo-web + rumbo-notifications | `node` |
| **JV-1** | Integrante 6 · @usuario | Java | rumbo-recommender | `java` |

## Dónde trabaja cada uno

| Código | Repo | Carpetas principales (ver [03-arquitectura-hexagonal.md](03-arquitectura-hexagonal.md)) |
|--------|------|------|
| CS-1 | rumbo-api-core, rumbo-infra | Módulo `Auth`/`Users` en todas las capas · `Rumbo.Adapters.External/Security` · `Program.cs` · `tests/Rumbo.ArchitectureTests` · `rumbo-infra/azure` |
| CS-2 | rumbo-api-core | Módulo `Catalog` en todas las capas (`Domain/Catalog`, `Application/Catalog`, `Controllers/Careers*`, `Programs*`, repositorios de catálogo) |
| CS-3 | rumbo-api-core | Módulos `Universities` y `Engagement` en todas las capas · `Rumbo.Adapters.External/Notifications` |
| ND-1 | rumbo-web | `src/shared/ui`, `src/shared/api`, `src/features/{search,programs,universities,favorites,vocational-test}` |
| ND-2 | rumbo-web, rumbo-notifications | `src/features/{auth,university-portal,admin}` en web · todo `rumbo-notifications` |
| JV-1 | rumbo-recommender | Todo el servicio: `domain`, `application`, `adapter`, migraciones Flyway |

## Qué hace cada uno

### CS-1 · Tech Lead backend (C#)
- Arquitectura hexagonal de la solución .NET: proyectos, regla de dependencias, pruebas de arquitectura, manejo de errores, logging.
- **Autenticación y usuarios**: registro, login, JWT, roles, autorización por políticas.
- **Dueño de Azure**: crea la infraestructura con `rumbo-infra/azure/provision.sh`, controla costos y accesos.
- CI/CD y despliegue de los servicios (con apoyo de cada dueño), entorno local en `rumbo-infra`.
- Revisa los PRs de arquitectura y es *maintainer* de la organización.

### CS-2 · Catálogo y búsqueda (C#)
- Entidades `Career` y `AcademicProgram`, migraciones y datos de ejemplo (seed).
- Endpoints públicos de carreras y programas: búsqueda, filtros, paginación, ordenamiento.
- Publica y mantiene el contrato OpenAPI que consumen el frontend y el servicio Java.

### CS-3 · Universidades y portal (C#)
- Entidad `University`, registro con verificación, perfil institucional.
- Endpoints del portal de universidad: CRUD de programas propios, solicitudes de información.
- Panel admin (aprobación de universidades, catálogo de carreras), favoritos.
- Integración con `rumbo-notifications` para enviar correos.

### ND-1 · Frontend estudiante (Node / Next.js)
- Scaffold de `rumbo-web`, sistema de diseño (componentes UI), layout, cliente HTTP y sesión.
- Páginas públicas: inicio, buscador, resultados con filtros, detalle de carrera/programa/universidad.
- Favoritos, comparador y la interfaz del test vocacional.
- Co-responsable de los wireframes en Figma.

### ND-2 · Frontend universidad/admin + servicio de notificaciones (Node)
- `rumbo-notifications` (hexagonal): subida de imágenes a Azure Blob Storage, correos y plantillas.
- En `rumbo-web`: login/registro, portal de universidad (dashboard, perfil, programas, solicitudes) y panel admin.
- Co-responsable de los wireframes en Figma.

### JV-1 · Servicio de recomendación (Java)
- Diseño del test vocacional (modelo RIASEC) y su ADR.
- `rumbo-recommender` (hexagonal): banco de preguntas, cálculo de puntajes, recomendación de carreras
  consumiendo `rumbo-api-core`, historial de resultados.
- Pruebas unitarias del algoritmo.

## Roles rotativos (cambian cada sprint)

| Rol | Qué hace | Sprint 0 | 1 | 2 | 3 | 4 | 5 |
|-----|----------|---|---|---|---|---|---|
| **Facilitador (Scrum Master)** | Modera la daily y la planeación, mantiene el tablero ordenado, detecta bloqueos | CS-1 | ND-1 | CS-2 | JV-1 | CS-3 | ND-2 |
| **QA del sprint** | Prueba en staging lo que se mergeó y abre bugs | ND-2 | CS-3 | ND-1 | CS-1 | JV-1 | CS-2 |
| **Docs** | Verifica que `rumbo-docs` refleje lo que se decidió en el sprint | JV-1 | CS-2 | CS-3 | ND-2 | CS-1 | ND-1 |

## Reglas del equipo

- **Revisión cruzada**: cada PR necesita 1 aprobación. Al menos una vez por sprint revisas un PR de *otro* stack (aprendes y detectas problemas de integración).
- **Bloqueado más de medio día → se avisa** en el canal del equipo y se marca el issue con `bloqueado`.
- **Pares de integración**: ND-1 ↔ CS-2 (búsqueda), ND-2 ↔ CS-3 (portal universidad y correos), JV-1 ↔ CS-2 (carreras por área), ND-1 ↔ JV-1 (test vocacional), CS-1 ↔ todos (autenticación).
- Las decisiones técnicas que afectan a más de un repo se toman en grupo y se registran en un ADR.
