# 07 · Convenciones de código, pruebas y seguridad

La estructura de carpetas de cada servicio está en [03-arquitectura-hexagonal.md](03-arquitectura-hexagonal.md).
Aquí van las reglas de estilo, cómo probar y qué cuidar en seguridad.

## 1. Generales (todos los repos)

- Código, nombres de variables, clases y endpoints **en inglés**. Documentación, issues y PRs **en español**.
- Endpoints REST en plural y kebab-case: `/api/info-requests`, no `/api/getInfoRequest`.
- JSON en `camelCase`. Fechas en ISO 8601 UTC (`2026-12-10T15:00:00Z`). Dinero en pesos colombianos, sin decimales.
- Errores: ProblemDetails `{ "status": 404, "type": "program_not_found", "title": "El programa no existe" }` (ver [error.json](api/contratos/error.json)) con el código HTTP correcto
  (400 datos inválidos, 401 sin sesión, 403 sin permiso, 404 no existe, 409 conflicto, 422 regla de negocio, 500 error interno).
- Paginación: `?page=1&pageSize=20` → `{ items: [], page, pageSize, totalItems, totalPages }`.
- Variables nuevas → se agregan a `.env.example` y a [09-despliegue.md](09-despliegue.md).
- `.editorconfig` en cada repo define indentación y finales de línea.

## 2. C# · nous-api-core

- .NET 10, `Nullable` y `ImplicitUsings` habilitados, `TreatWarningsAsErrors` en Domain y Application.
- `PascalCase` para clases, métodos y propiedades; `_camelCase` para campos privados; `I` al inicio de las interfaces.
- Puertos de salida: `I<Algo>Repository`, `I<Algo>Sender`. Adaptadores: prefijo de la tecnología (`EfProgramRepository`, `HttpNotificationSender`).
- Casos de uso: `<Verbo><Sustantivo>UseCase` con su `Command` (escribe) o `Query` (lee).
- Métodos async terminan en `Async` y reciben `CancellationToken`.
- Validación de entrada con FluentValidation en la capa de aplicación; reglas de negocio en el dominio.
- Nunca se devuelven entidades: siempre DTOs. El mapeo entidad ↔ tabla vive solo en `Nous.Adapters.Persistence`.
- Formato: `dotnet format` antes del PR (el CI lo verifica).
- Migraciones: `dotnet ef migrations add <Nombre> -p src/Nous.Adapters.Persistence -s src/Nous.Adapters.WebApi`.

## 3. Node / TypeScript · nous-web y nous-notifications

- TypeScript `strict`. Nada de `any` salvo justificado en el PR.
- ESLint + Prettier; `npm run lint` debe pasar.
- `camelCase` para variables y funciones, `PascalCase` para componentes, clases y tipos; componentes en `PascalCase.tsx`.
- **nous-notifications**: los casos de uso reciben sus puertos por constructor; solo `container.ts` crea adaptadores.
  Validación de requests con Zod en `adapters/in/http/schemas`.
- **nous-web**: componentes de servidor por defecto; `"use client"` solo cuando haga falta.
  Ningún componente llama `fetch` directo: se usa `src/features/<x>/api.ts`, que usa `src/shared/api/httpClient.ts`.
  `next.config` con `output: 'standalone'` (lo necesita el despliegue en Azure).

## 4. Java · nous-recommender

- Java 21, Spring Boot 4, Maven Wrapper (`./mvnw`).
- `domain` sin anotaciones de Spring ni JPA. Las entidades JPA viven en `adapter/out/persistence/entity`.
- Puertos: `<Accion>UseCase` (entrada), `<Algo>Port` (salida). Adaptadores: `<Tecnologia><Algo>Adapter`.
- DTOs y comandos con `record`. Inyección por constructor (sin `@Autowired` en campos).
- Migraciones Flyway en `src/main/resources/db/migration` (`V1__init.sql`, `V2__seed_questions.sql`).
- Formato: el formateador por defecto de IntelliJ (acordado en el equipo).

## 5. Estrategia de pruebas

| Nivel | Qué se prueba | Herramientas | Obligatorio |
|-------|---------------|--------------|-------------|
| **Dominio** | Reglas de negocio de las entidades | xUnit · JUnit 5 · Vitest | Sí, toda regla nueva |
| **Casos de uso** | Orquestación, con **puertos falsos** en memoria (sin base de datos) | xUnit · JUnit + Mockito · Vitest | Sí, todo caso de uso |
| **Adaptadores** | Repositorios contra PostgreSQL real en contenedor; endpoints HTTP | Testcontainers · WebApplicationFactory · MockMvc · supertest | Los críticos (auth, búsqueda, CRUD de programas) |
| **Arquitectura** | Que nadie rompa la regla de dependencias | NetArchTest · ArchUnit · dependency-cruiser | Sí, una vez por servicio |
| **Frontend** | Componentes con lógica y formularios | Vitest + Testing Library | Formularios y filtros |
| **Manual en staging** | Flujo completo de punta a punta | El QA del sprint | Cada sprint |

Meta: **70 % de cobertura** en Dominio + Aplicación. No se persigue cobertura en controladores triviales.

## 6. Seguridad (checklist de cada PR)

- [ ] **Autorización en el servidor**: cada endpoint privado verifica rol y **propiedad**
      (una universidad solo toca *sus* programas; un estudiante solo ve *sus* favoritos). Ocultar un botón no es seguridad.
- [ ] Contraseñas solo con hash (BCrypt / ASP.NET Identity). Nunca se registran en logs.
- [ ] JWT: expiración de 60 min, se valida firma, emisor y expiración en los 3 backends.
- [ ] Entrada validada (FluentValidation, Bean Validation, Zod). Nunca SQL concatenado: solo EF Core / JPA / parámetros.
- [ ] Subida de archivos: solo `jpg`, `png`, `webp`, máximo 2 MB, nombre generado por el servidor.
- [ ] CORS: solo el dominio de la web (`WEB_URL`), nunca `*` en producción.
- [ ] Ningún secreto en el código, issues, PRs ni capturas. Si se filtra uno: se avisa y se **rota** de inmediato.
- [ ] Errores 500 sin detalles internos (stack traces solo en logs / Application Insights).
- [ ] Datos personales de estudiantes (nombre, teléfono, correo): solo los ve la universidad a la que el estudiante escribió.
