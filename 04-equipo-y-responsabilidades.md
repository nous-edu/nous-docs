# 04 · Equipo y responsabilidades

Cada integrante es **dueño** de una parte del sistema. Ser dueño significa: la construye, la mantiene,
revisa los cambios que otros hagan en ella y responde preguntas sobre ella.
Los roles se pueden intercambiar por acuerdo del equipo: se cambia aquí, en `CODEOWNERS` y en los asignados del tablero.

## 1. Quién es quién

| Código | Integrante | Stack | Rol | Repos | Equipo GitHub |
|--------|-----------|-------|-----|-------|---------------|
| **LP** | @leonardo-200224 | Node | **Líder del proyecto** + portal de universidades/admin + notificaciones + Azure | nous-web, nous-notifications, nous-infra | `maintainers`, `node` |
| **CS-1** | @ChrisOnfroy | C# | Tech lead backend: arquitectura y autenticación | nous-api-core | `dotnet` |
| **CS-2** | @KevinGo24 | C# | Catálogo y búsqueda | nous-api-core | `dotnet` |
| **CS-3** | @juanjo2409 | C# | Universidades, portal y solicitudes | nous-api-core | `dotnet` |
| **ND-1** | @rodriguezvjhona-droid | Node | Frontend del estudiante y sistema de diseño | nous-web | `node` |
| **JV-1** | @IsaacRG5 | Java | Test vocacional y recomendaciones | nous-recommender | `java` |

## 2. Qué es de cada uno (propiedad de carpetas)

Esta tabla es la regla principal para **no pisarse**: cada carpeta tiene un dueño.
`CODEOWNERS` la aplica automáticamente: si tocas algo de otro, GitHub le pide revisión a esa persona.

### nous-api-core (C#)
| Dueño | Módulo | Carpetas (en todas las capas) |
|-------|--------|-------------------------------|
| @ChrisOnfroy (CS-1) | `Auth`, `Users`, `Common` | `Domain/{Users,Common}`, `Application/{Auth,Users}`, `Controllers/Auth*`, `Adapters.External/Security`, `Program.cs`, `tests/Nous.ArchitectureTests` |
| @KevinGo24 (CS-2) | `Catalog` | `Domain/Catalog`, `Application/Catalog`, `Controllers/{Careers,Programs}*`, `Persistence/**/Catalog*`, seed de datos |
| @juanjo2409 (CS-3) | `Universities`, `Engagement`, `Admin` | `Domain/{Universities,Engagement}`, `Application/{Universities,Engagement,Admin}`, `Controllers/{Me*,Admin*,Universities*}`, `Adapters.External/Notifications` |

### nous-web (Next.js)
| Dueño | Carpetas |
|-------|----------|
| @rodriguezvjhona-droid (ND-1) | `src/shared/**` (UI, cliente HTTP), `src/features/{auth,search,programs,universities,favorites,vocational-test}`, `src/app/(public)` |
| @leonardo-200224 (LP) | `src/features/{university-portal,admin}`, `src/app/universidad`, `src/app/admin`, `next.config`, despliegue |

### Otros repos
| Dueño | Repo |
|-------|------|
| @leonardo-200224 (LP) | nous-notifications (completo), nous-infra (completo), nous-docs (aprueba cambios de reglas) |
| @IsaacRG5 (JV-1) | nous-recommender (completo) |

## 3. Qué hace cada uno

### LP · @leonardo-200224 — Líder del proyecto (Node)
- Organiza el tablero, modera la planeación del Sprint 0 y hace los *releases* (`develop → main`).
- **Dueño de Azure**: crea la suscripción y la infraestructura con `nous-infra/azure/provision.sh`, controla costos y secretos.
- `nous-notifications` (hexagonal): subida de imágenes a Azure Blob Storage, correos y plantillas.
- En `nous-web`: portal de universidad (dashboard, perfil, programas, solicitudes) y panel admin.
- Co-responsable de los wireframes en Figma.

### CS-1 · @ChrisOnfroy — Tech lead backend (C#)
- **Crea el esqueleto hexagonal** de `nous-api-core` en los primeros 2 días (los otros dos C# dependen de esto).
- Regla de dependencias, pruebas de arquitectura (NetArchTest), manejo de errores, logging.
- Autenticación y usuarios: registro, login, JWT, roles y políticas de autorización (los usan todos los servicios).
- Dueño de `Program.cs`: cada módulo se registra con una sola línea (ver §5).

### CS-2 · @KevinGo24 — Catálogo y búsqueda (C#)
- Entidades `Career` y `AcademicProgram`, sus migraciones y los datos de ejemplo.
- Endpoints públicos de carreras y programas: búsqueda, filtros, paginación, ordenamiento.
- Publica el contrato OpenAPI que consumen el frontend y el servicio Java.

### CS-3 · @juanjo2409 — Universidades y portal (C#)
- Entidad `University`, registro con verificación, perfil institucional.
- Endpoints del portal de universidad: CRUD de programas propios, solicitudes de información, favoritos.
- Panel admin (aprobar/rechazar universidades) e integración con `nous-notifications` para correos.

### ND-1 · @rodriguezvjhona-droid — Frontend del estudiante (Node)
- Esqueleto de `nous-web`, sistema de diseño (componentes UI), cliente HTTP y sesión.
- Login y registro, inicio, buscador, resultados con filtros, detalle de carrera/programa/universidad.
- Favoritos, comparador e interfaz del test vocacional.
- Co-responsable de los wireframes en Figma.

### JV-1 · @IsaacRG5 — Recomendaciones (Java)
- Diseño del test vocacional (modelo RIASEC) y su ADR.
- `nous-recommender` (hexagonal): preguntas, puntajes, recomendación consultando `nous-api-core`, historial.
- Pruebas unitarias del algoritmo.

## 4. Orden de arranque (Sprint 0) — quién espera a quién

```mermaid
flowchart LR
  CS1[CS-1 esqueleto<br/>nous-api-core<br/>día 1-2] --> CS2[CS-2 catálogo]
  CS1 --> CS3[CS-3 universidades]
  ND1[ND-1 esqueleto nous-web<br/>+ componentes UI<br/>día 1-2] --> LPw[LP portal universidad]
  CS2 -- contrato OpenAPI --> ND1b[ND-1 búsqueda]
  CS2 -- carreras por área --> JV[JV-1 recomendaciones]
  LP[LP Azure + notifications] --> DEP[Despliegue staging]
```

| Mientras espera... | ...hace esto (sin bloquearse) |
|--------------------|-------------------------------|
| CS-2 espera el esqueleto de CS-1 | Prepara los datos de ejemplo (JSON de carreras y universidades reales) y diseña las entidades del catálogo en el issue |
| CS-3 espera el esqueleto de CS-1 | Diseña las entidades de universidad y escribe el contrato de sus endpoints en el issue |
| LP espera el esqueleto web de ND-1 | Arranca `nous-notifications` y la cuenta de Azure, que no dependen de nadie |
| ND-1 / LP esperan endpoints reales | Trabajan con **datos simulados** (MSW o JSON locales) con la forma del contrato acordado |
| JV-1 espera las carreras de CS-2 | Su servicio es independiente: el puerto `CareerCatalogPort` usa un adaptador falso hasta que exista el endpoint |

## 5. Reglas para no pisarnos

**Ramas y PRs**
1. Una rama por issue, desde `develop` actualizado: `feature/<n>-descripcion`.
2. **Actualiza tu rama todos los días**: `git fetch origin && git rebase origin/develop`.
3. PRs **pequeños** (idealmente menos de 400 líneas) y que no vivan más de **3 días**.
4. Revisa los PRs que te asignen en menos de **24 horas**. Un PR esperando bloquea a otro.

**Carpetas de otros**
5. Solo trabajas en tus carpetas (§2). Si necesitas cambiar algo de otro: **coméntalo en su issue o en el canal** antes; CODEOWNERS le pedirá revisión.
6. ¿Necesitas un componente UI nuevo y no eres ND-1? Créalo primero dentro de tu `features/<x>/components`; si sirve para todos, ND-1 lo mueve a `shared/ui`.

**Archivos compartidos (los que más conflictos generan)**
| Archivo | Regla |
|---------|-------|
| `Program.cs` (api-core) | Cada módulo tiene su propio `DependencyInjection.cs` con `AddCatalogModule()`, `AddUniversitiesModule()`... `Program.cs` solo tiene **una línea por módulo** y la agrega CS-1 |
| `NousDbContext` y migraciones EF | Cada módulo configura sus tablas en su propia carpeta (`IEntityTypeConfiguration`). **Antes de crear una migración, avisa en `#backend-dotnet`**; solo una migración en revisión a la vez. Si chocan: borra tu migración, haz rebase y vuelve a generarla |
| `package.json` / `package-lock.json` | Una dependencia nueva por PR. En conflicto, no se edita a mano: rebase y `npm install` |
| `pom.xml`, `*.csproj` | Igual: dependencias nuevas en PRs separados y avisando |
| Contratos de API (endpoints, JSON) | Se acuerdan **en el issue antes de programar**. Cambiar un contrato ya usado requiere avisar a quien lo consume (pares de integración) |

**Pares de integración** (hablan directo cuando su trabajo se cruza)
ND-1 ↔ CS-2 (búsqueda) · LP ↔ CS-3 (portal universidad y correos) · JV-1 ↔ CS-2 (carreras por área) · ND-1 ↔ JV-1 (test vocacional) · CS-1 ↔ todos (autenticación y JWT).

**Comunicación**
- Daily (escrita o en llamada): qué hice, qué haré, qué me bloquea.
- **Bloqueado más de medio día → se avisa** y se marca el issue con `bloqueado`.
- Decisiones que afectan a más de un repo: se toman en grupo y se registran en un ADR.
- Al menos una vez por sprint, revisa un PR de **otro** stack.
- **Quién revisa a quién por defecto**: C# entre ellos (CS-1 ↔ CS-2 ↔ CS-3); ND-1 ↔ LP; los PRs de JV-1 los revisa CS-2 (@KevinGo24), único de Java.

## 6. Roles rotativos (cambian cada sprint)

| Rol | Qué hace | Sprint 0 | 1 | 2 | 3 | 4 | 5 |
|-----|----------|---|---|---|---|---|---|
| **Facilitador** | Modera la daily y la planeación, mantiene el tablero, detecta bloqueos | LP | ND-1 | CS-2 | JV-1 | CS-3 | CS-1 |
| **QA del sprint** | Prueba en staging lo que se mergeó y abre bugs | CS-3 | LP | ND-1 | CS-1 | JV-1 | CS-2 |
| **Docs** | Verifica que `nous-docs` refleje lo decidido en el sprint | JV-1 | CS-2 | CS-3 | LP | CS-1 | ND-1 |
