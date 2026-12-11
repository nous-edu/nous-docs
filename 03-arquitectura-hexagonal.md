# 03 · Arquitectura hexagonal (puertos y adaptadores)

Los tres backends (**nous-api-core**, **nous-recommender**, **nous-notifications**) siguen la
misma arquitectura. Si entiendes uno, entiendes los tres. Decisión registrada en
[adr/005-arquitectura-hexagonal.md](adr/005-arquitectura-hexagonal.md).

## 1. La idea en una frase

> El **núcleo** (dominio + casos de uso) contiene las reglas del negocio y **no sabe nada** del mundo exterior.
> El mundo exterior (HTTP, PostgreSQL, Azure, correo) se conecta al núcleo a través de **puertos** (interfaces)
> que implementan los **adaptadores**.

Así podemos cambiar PostgreSQL por otra base, o Azure Blob por otro almacenamiento, **sin tocar la lógica**,
y probar la lógica **sin base de datos ni servidor**.

```mermaid
flowchart LR
  subgraph IN[Adaptadores de entrada]
    REST[Controlador REST]
    TEST[Pruebas]
  end
  subgraph CORE[Núcleo]
    PIN([Puerto de entrada<br/>caso de uso])
    UC[Casos de uso]
    DOM[Dominio<br/>entidades y reglas]
    POUT([Puerto de salida<br/>interfaz])
    PIN --> UC --> DOM
    UC --> POUT
  end
  subgraph OUT[Adaptadores de salida]
    DB[Repositorio<br/>PostgreSQL]
    BLOB[Azure Blob]
    HTTP[Cliente HTTP<br/>otro servicio]
  end
  REST --> PIN
  TEST --> PIN
  POUT -. implementado por .-> DB
  POUT -. implementado por .-> BLOB
  POUT -. implementado por .-> HTTP
```

## 2. Las 4 piezas

| Pieza | Qué contiene | Qué NO contiene | Ejemplo |
|-------|--------------|-----------------|---------|
| **Dominio** | Entidades, *value objects*, reglas de negocio, errores del negocio | Frameworks, anotaciones de base de datos, HTTP, JSON | `AcademicProgram`, `Money`, regla "un programa publicado debe tener costo y duración" |
| **Aplicación** (casos de uso + puertos) | Un caso de uso por acción del sistema; interfaces de **entrada** (lo que el sistema ofrece) y de **salida** (lo que necesita) | SQL, controladores, SDKs de Azure | `SearchProgramsUseCase`, `IProgramRepository` |
| **Adaptadores de entrada** | Controladores REST, validación del request, mapeo JSON ↔ DTO, autenticación | Reglas de negocio | `ProgramsController` |
| **Adaptadores de salida** | Implementaciones de los puertos de salida: base de datos, Azure, otros servicios | Reglas de negocio | `EfProgramRepository`, `AzureBlobImageStorage` |

## 3. La regla de dependencias (la única que importa)

```
Adaptadores  ──►  Aplicación  ──►  Dominio
```

- El **dominio** no depende de nadie.
- La **aplicación** solo depende del dominio.
- Los **adaptadores** dependen de la aplicación (implementan sus puertos o llaman sus casos de uso).
- **Nunca al revés**: un caso de uso jamás importa EF Core, Spring Data, Express ni el SDK de Azure.
- La conexión (qué adaptador implementa qué puerto) se hace en **un solo lugar**: la *raíz de composición*
  (`Program.cs` en .NET, clases `@Configuration` en Spring, `container.ts` en Node).

Esta regla se verifica con pruebas automáticas de arquitectura (NetArchTest en .NET, ArchUnit en Java,
`dependency-cruiser` en Node), que corren en el CI. Si alguien la rompe, el PR falla.

## 4. Estructura por servicio

### nous-api-core (C# .NET)

```
nous-api-core/
├── src/
│   ├── Nous.Domain/                      ← DOMINIO (sin paquetes NuGet externos)
│   │   ├── Universities/   University.cs, UniversityStatus.cs
│   │   ├── Catalog/        Career.cs, AcademicProgram.cs, Money.cs
│   │   ├── Users/          User.cs, Role.cs
│   │   ├── Engagement/     Favorite.cs, InfoRequest.cs
│   │   └── Common/         DomainException.cs, Entity.cs
│   │
│   ├── Nous.Application/                 ← CASOS DE USO + PUERTOS
│   │   ├── Catalog/
│   │   │   ├── SearchPrograms/   SearchProgramsUseCase.cs, SearchProgramsQuery.cs, ProgramSummaryDto.cs
│   │   │   └── PublishProgram/   PublishProgramUseCase.cs, PublishProgramCommand.cs, Validator.cs
│   │   ├── Universities/ ...
│   │   ├── Auth/ ...
│   │   └── Ports/
│   │       └── Out/      IProgramRepository.cs, IUniversityRepository.cs, IUserRepository.cs,
│   │                     IPasswordHasher.cs, ITokenIssuer.cs, INotificationSender.cs, IClock.cs
│   │
│   ├── Nous.Adapters.WebApi/             ← ADAPTADOR DE ENTRADA + raíz de composición
│   │   ├── Controllers/  ProgramsController.cs, AuthController.cs, MeUniversityController.cs ...
│   │   ├── Middlewares/  ErrorHandlingMiddleware.cs
│   │   └── Program.cs    (registra casos de uso y adaptadores en el contenedor de DI)
│   │
│   ├── Nous.Adapters.Persistence/        ← ADAPTADOR DE SALIDA: PostgreSQL con EF Core
│   │   ├── NousDbContext.cs
│   │   ├── Configurations/  (mapeo de entidades, esquema "core")
│   │   ├── Repositories/    EfProgramRepository.cs ...
│   │   └── Migrations/
│   │
│   └── Nous.Adapters.External/           ← ADAPTADORES DE SALIDA: JWT, BCrypt, cliente de notifications
│       ├── Security/        JwtTokenIssuer.cs, BCryptPasswordHasher.cs
│       └── Notifications/   HttpNotificationSender.cs
│
└── tests/
    ├── Nous.Domain.Tests/          reglas del dominio
    ├── Nous.Application.Tests/     casos de uso con puertos falsos (en memoria)
    ├── Nous.Adapters.Tests/        repositorios contra PostgreSQL real (Testcontainers) y endpoints
    └── Nous.ArchitectureTests/     verifica la regla de dependencias (NetArchTest)
```

**Referencias entre proyectos:** `Application → Domain`; `Persistence → Application`; `External → Application`;
`WebApi → Application, Persistence, External` (solo para registrar dependencias en `Program.cs`).

**Cómo se reparten los 3 de C#:** por **módulo vertical**, no por capa. Cada uno trabaja su módulo
en todas las capas: CS-1 `Auth/Users`, CS-2 `Catalog`, CS-3 `Universities/Engagement`. Así no se pisan
(detalle de carpetas y reglas en [04-equipo-y-responsabilidades.md](04-equipo-y-responsabilidades.md)).

### nous-recommender (Java Spring Boot)

```
src/main/java/com/nous/recommender/
├── domain/                          ← DOMINIO (Java puro, sin anotaciones de Spring ni JPA)
│   ├── model/      Question.java, AnswerOption.java, RiasecArea.java, RiasecProfile.java, TestAttempt.java
│   └── service/    ScoringPolicy.java          (calcula el perfil a partir de las respuestas)
├── application/
│   ├── port/in/    GetQuestionsUseCase.java, SubmitTestUseCase.java, GetMyAttemptsUseCase.java
│   ├── port/out/   QuestionRepositoryPort.java, AttemptRepositoryPort.java, CareerCatalogPort.java
│   └── service/    SubmitTestService.java ...  (implementan los puertos de entrada)
├── adapter/
│   ├── in/web/            TestController.java, dto/
│   ├── out/persistence/   entity/ (JPA), SpringData repos, JpaAttemptRepositoryAdapter.java
│   └── out/coreapi/       CoreApiCareerCatalogAdapter.java   (RestClient → nous-api-core)
└── config/                BeanConfig.java (raíz de composición), SecurityConfig.java (JWT)

src/test/java/...          domain (JUnit), application (Mockito/fakes), adapter (Testcontainers), ArchitectureTest (ArchUnit)
src/main/resources/db/migration/   V1__init.sql, V2__seed_questions.sql (Flyway, esquema "recommender")
```

### nous-notifications (Node.js + TypeScript)

```
src/
├── domain/              EmailMessage.ts, ImageFile.ts (reglas: tipos permitidos, tamaño máximo 2 MB)
├── application/
│   ├── ports/in/        SendEmail.ts, UploadImage.ts            (interfaces de casos de uso)
│   ├── ports/out/       EmailSender.ts, ImageStorage.ts, TemplateRenderer.ts
│   └── use-cases/       sendEmail.ts, uploadImage.ts
├── adapters/
│   ├── in/http/         routes/, middlewares/ (jwt, api-key), schemas/ (Zod)
│   ├── out/email/       ResendEmailSender.ts
│   ├── out/storage/     AzureBlobImageStorage.ts
│   └── out/templates/   HandlebarsTemplateRenderer.ts, templates/*.hbs
├── container.ts         (raíz de composición: une puertos con adaptadores)
└── index.ts             (arranca Express)
tests/                   unit (casos de uso con fakes), integration (rutas con supertest)
```

### nous-web (Next.js)

El frontend **no** usa hexagonal completa (no tiene lógica de negocio propia), pero sí la misma idea
de aislar lo externo: las llamadas HTTP viven en un solo lugar y los componentes no hacen `fetch` directo.

```
src/
├── app/                      rutas (App Router): (public)/, universidad/, admin/
├── features/
│   ├── search/               components/, hooks/, api.ts
│   ├── programs/  universities/  vocational-test/  favorites/  auth/  admin/
├── shared/
│   ├── ui/                   botones, inputs, tarjetas, chips (sistema de diseño)
│   ├── api/                  httpClient.ts (token, errores, URLs base)
│   └── lib/                  utilidades, formato de moneda y fechas
└── types/                    tipos de los contratos (generados del OpenAPI si es posible)
```

## 5. Ejemplo completo: "buscar programas" en nous-api-core

Sigue el camino de una petición `GET /api/programs?careerId=...&city=Medellín`:

```csharp
// 1. Dominio — Nous.Domain/Catalog/AcademicProgram.cs  (no se llama "Program" para no chocar con Program.cs)
public class AcademicProgram : Entity
{
    public string Title { get; private set; }
    public Money CostPerSemester { get; private set; }
    public int DurationSemesters { get; private set; }
    public bool IsPublished { get; private set; }

    public void Publish()
    {
        if (CostPerSemester is null || DurationSemesters <= 0)
            throw new DomainException("program_incomplete", "Un programa necesita costo y duración para publicarse");
        IsPublished = true;
    }
}

// 2. Puerto de salida — Nous.Application/Ports/Out/IProgramRepository.cs
public interface IProgramRepository
{
    Task<PagedResult<AcademicProgram>> SearchAsync(ProgramFilter filter, CancellationToken ct);
}

// 3. Caso de uso — Nous.Application/Catalog/SearchPrograms/SearchProgramsUseCase.cs
public class SearchProgramsUseCase(IProgramRepository programs)
{
    public async Task<PagedResult<ProgramSummaryDto>> ExecuteAsync(SearchProgramsQuery q, CancellationToken ct)
    {
        var page = await programs.SearchAsync(q.ToFilter(onlyPublished: true), ct);
        return page.Map(ProgramSummaryDto.From);
    }
}

// 4. Adaptador de salida — Nous.Adapters.Persistence/Repositories/EfProgramRepository.cs
public class EfProgramRepository(NousDbContext db) : IProgramRepository
{
    public Task<PagedResult<AcademicProgram>> SearchAsync(ProgramFilter f, CancellationToken ct) =>
        db.Programs.Where(p => p.IsPublished)
                   .WhereIf(f.City != null, p => p.City == f.City)
                   .ToPagedAsync(f.Page, f.PageSize, ct);
}

// 5. Adaptador de entrada — Nous.Adapters.WebApi/Controllers/ProgramsController.cs
[ApiController, Route("api/programs")]
public class ProgramsController(SearchProgramsUseCase search) : ControllerBase
{
    [HttpGet]
    public Task<PagedResult<ProgramSummaryDto>> Get([FromQuery] SearchProgramsQuery q, CancellationToken ct)
        => search.ExecuteAsync(q, ct);
}

// 6. Raíz de composición — Nous.Adapters.WebApi/Program.cs
builder.Services.AddScoped<SearchProgramsUseCase>();
builder.Services.AddScoped<IProgramRepository, EfProgramRepository>();
```

**Prueba del caso de uso sin base de datos** (`Nous.Application.Tests`): se crea un
`FakeProgramRepository` en memoria que implementa `IProgramRepository` y se prueba `SearchProgramsUseCase` directamente.

## 6. Para agregar una funcionalidad nueva (receta)

1. **Dominio**: ¿hay una regla nueva? Agrégala a la entidad y pruébala.
2. **Puerto de salida**: ¿necesitas algo de afuera (guardar, consultar, enviar)? Define o amplía la interfaz en `Ports/Out`.
3. **Caso de uso**: crea la carpeta de la acción con su comando/consulta, DTO y validador. Pruébalo con fakes.
4. **Adaptador de salida**: implementa el puerto (repositorio, cliente HTTP). Si cambia el modelo, crea la migración.
5. **Adaptador de entrada**: agrega el endpoint, que solo llama al caso de uso.
6. **Composición**: registra el caso de uso y el adaptador.
7. **Contrato**: revisa que Swagger muestre el endpoint y avisa al equipo que lo consume.

## 7. Errores comunes (y cómo evitarlos)

| Error | Por qué está mal | Qué hacer |
|-------|------------------|-----------|
| Lógica en el controlador (`if` de negocio, cálculos) | No se puede probar sin HTTP y se duplica | Muévela al caso de uso o al dominio |
| El caso de uso usa `DbContext` / `JpaRepository` directamente | Rompe la regla de dependencias | Usa el puerto de salida |
| Devolver entidades del dominio o de JPA/EF en la API | Expone detalles internos y causa ciclos JSON | Devuelve DTOs |
| Anotaciones `@Entity` o atributos de EF en el dominio | El dominio queda atado a la base | Mapea en el adaptador de persistencia |
| Un puerto "genérico" gigante (`IRepository<T>` con 20 métodos) | Difícil de entender y de simular | Puertos pequeños, con los métodos que el caso de uso necesita |
