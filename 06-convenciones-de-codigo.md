# 06 · Convenciones de código

## Generales (todos los repos)
- Código, nombres de variables, clases y endpoints **en inglés**. Documentación, issues y PRs **en español**.
- Endpoints REST en plural y kebab-case: `/api/info-requests`, no `/api/getInfoRequest`.
- JSON en `camelCase`. Fechas en ISO 8601 UTC (`2026-12-10T15:00:00Z`).
- Errores: `{ "error": "program_not_found", "message": "El programa no existe" }` con el código HTTP correcto (400, 401, 403, 404, 409, 422, 500).
- Paginación: `?page=1&pageSize=20` → `{ items: [], page, pageSize, totalItems, totalPages }`.
- Nada de secretos en el código. Variables nuevas → se agregan a `.env.example` y a [08-despliegue.md](08-despliegue.md).
- `.editorconfig` en cada repo define indentación y finales de línea.

## C# · rumbo-api-core
- .NET 10, `Nullable` habilitado, `ImplicitUsings`.
- Estructura por capas:
  ```
  src/Rumbo.Api            → controllers/endpoints, middlewares, configuración
  src/Rumbo.Application    → casos de uso, DTOs, validadores (FluentValidation), interfaces
  src/Rumbo.Domain         → entidades y reglas de negocio (sin dependencias externas)
  src/Rumbo.Infrastructure → EF Core, repositorios, clientes HTTP (notifications)
  tests/Rumbo.UnitTests    → xUnit
  tests/Rumbo.IntegrationTests
  ```
- `PascalCase` para clases, métodos y propiedades; `_camelCase` para campos privados; `I` para interfaces.
- Métodos async terminan en `Async` y reciben `CancellationToken`.
- Nunca devolver entidades de EF directamente: siempre DTOs.
- Formato: `dotnet format` antes de abrir el PR.
- Migraciones: `dotnet ef migrations add <NombreDescriptivo>`; una migración por PR que cambie el modelo.

## Node / TypeScript · rumbo-web y rumbo-notifications
- TypeScript en modo `strict`. Nada de `any` salvo justificado.
- ESLint + Prettier; `npm run lint` debe pasar.
- `camelCase` para variables y funciones, `PascalCase` para componentes y tipos, archivos de componentes `PascalCase.tsx`.
- **rumbo-web**: App Router. Componentes de servidor por defecto; `"use client"` solo cuando haga falta.
  Llamadas a APIs centralizadas en `src/lib/api/`. Rutas: `/(public)`, `/universidad/*`, `/admin/*`.
- **rumbo-notifications**: `src/routes`, `src/services`, `src/middlewares`, `src/templates`. Validación con Zod.
- Pruebas con Vitest (y Testing Library en web).

## Java · rumbo-recommender
- Java 21, Spring Boot 3, Maven Wrapper (`./mvnw`).
- Paquetes por funcionalidad: `com.rumbo.recommender.test`, `...question`, `...recommendation`, `...security`, `...config`.
- Controller → Service → Repository. DTOs con `record`.
- Migraciones con Flyway en `src/main/resources/db/migration` (`V1__init.sql`, `V2__seed_questions.sql`).
- Pruebas con JUnit 5 + Mockito. `./mvnw verify` debe pasar.
- Formato: Google Java Style (o el formateador por defecto de IntelliJ, acordado en el equipo).
