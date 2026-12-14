# Guía CS-1 · @ChrisOnfroy: base hexagonal de nous-api-core

> **Issue:** [nous-api-core#3](https://github.com/nous-edu/nous-api-core/issues/3) (y después [#19](https://github.com/nous-edu/nous-api-core/issues/19) y [#4](https://github.com/nous-edu/nous-api-core/issues/4))
> **Responsable:** @ChrisOnfroy (CS-1) · **Revisa:** @KevinGo24 (CS-2)
> **Rama:** `feature/#3-implementar-arquitecura-hexagonal` (la que ya creaste)
> **Lee antes:** [03-arquitectura-hexagonal.md](../03-arquitectura-hexagonal.md), [04-equipo §5](../04-equipo-y-responsabilidades.md), [07-convenciones](../07-convenciones-de-codigo.md)
> **Requisitos:** .NET SDK 10, Docker (para PostgreSQL), `dotnet-ef` (`dotnet tool install -g dotnet-ef`)

**Por qué es urgente:** esta tarea bloquea **29 tareas y a los otros 5 integrantes**
(ver `REPORTE-EQUIPO.md` en nous-setup). KevinGo24 y juanjo2409 no pueden crear sus entidades
hasta que exista esta base. Todo el código de esta guía **ya fue probado**: compila sin advertencias,
pasa `dotnet format` del CI, las pruebas pasan y la API responde `/health` contra PostgreSQL.

## Qué cubre esta guía

| Criterio del issue #3 | Dónde |
|---|---|
| 5 proyectos con la regla de dependencias | Pasos 1 y 2 (ya creaste los proyectos) |
| EF Core + Npgsql, esquema `core`, `Database.Migrate()` | Pasos 3 y 5 |
| Un archivo de registro por módulo (para no pisarse en `Program.cs`) | Paso 6 |
| Swagger, `/health` y manejo de errores | Pasos 6 y 7 |
| Proyectos de prueba + NetArchTest (adelanta el #19) | Paso 8 |
| CI en verde | Paso 9 |

## Tus archivos

```
src/Nous.Domain/Common/**                     Entity, DomainException
src/Nous.Application/Ports/Out/IClock.cs      primer puerto de salida (ejemplo)
src/Nous.Adapters.Persistence/                NousDbContext + DependencyInjection
src/Nous.Adapters.External/                   SystemClock + DependencyInjection
src/Nous.Adapters.WebApi/Program.cs           raíz de composición (solo tú lo editas)
src/Nous.Adapters.WebApi/Middlewares/**       ErrorHandlingMiddleware
src/Nous.Adapters.WebApi/Modules/**           creas los 3 archivos; después cada dueño edita el suyo
tests/**                                      los 4 proyectos de prueba
```

## Orden

1. **Bloque 1 (hoy):** pasos 0 a 2 y **abre el PR en borrador**. Con eso KevinGo24 y juanjo2409 ya ven la estructura.
2. **Bloque 2:** pasos 3 a 9, y cambia el PR a *Ready for review*.

---

## Paso 0: rama actualizada

El nombre de tu rama tiene `#`, así que en la terminal va **entre comillas**:

```bash
cd nous-api-core
git fetch origin
git checkout 'feature/#3-implementar-arquitecura-hexagonal'
git pull
git rebase origin/develop        # trae los últimos cambios de develop
```

## Paso 1: limpiar la plantilla

Quita los `Class1.cs`, el ejemplo del clima y el paquete de OpenAPI que trae la plantilla (usaremos Swagger):

```bash
rm -f src/*/Class1.cs src/Nous.Adapters.WebApi/Nous.Adapters.WebApi.http
dotnet remove src/Nous.Adapters.WebApi package Microsoft.AspNetCore.OpenApi
```

Borra todo el contenido de `src/Nous.Adapters.WebApi/Program.cs` (lo reemplazas en el paso 6).

## Paso 2: referencias entre proyectos

Esta es **la regla de dependencias**: Adaptadores → Aplicación → Dominio. Nunca al revés.

```bash
dotnet add src/Nous.Application reference src/Nous.Domain
dotnet add src/Nous.Adapters.Persistence reference src/Nous.Application
dotnet add src/Nous.Adapters.External reference src/Nous.Application
dotnet add src/Nous.Adapters.WebApi reference src/Nous.Application src/Nous.Adapters.Persistence src/Nous.Adapters.External
```

Haz commit y **abre el PR en borrador**:

```bash
git add -A
git commit -m "chore(api-core): referencias entre capas de la arquitectura hexagonal (#3)"
git push
gh pr create --draft --base develop --title "feat(api-core): base hexagonal de la solución" --body "Closes #3"
```

Avisa en el canal: *"La estructura base ya está en el PR, pueden mirarla"*.

## Paso 3: paquetes NuGet

**Importante:** usa estas versiones exactas. Sin `--version`, NuGet instala la versión 11, que es para .NET 11 y **no compila** con .NET 10.

```bash
dotnet add src/Nous.Adapters.Persistence package Npgsql.EntityFrameworkCore.PostgreSQL --version 10.0.4
dotnet add src/Nous.Adapters.External package Microsoft.Extensions.DependencyInjection.Abstractions --version 10.0.16
dotnet add src/Nous.Adapters.WebApi package Microsoft.EntityFrameworkCore.Design --version 10.0.16
dotnet add src/Nous.Adapters.WebApi package Swashbuckle.AspNetCore --version 10.3.1
dotnet add src/Nous.Adapters.WebApi package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore --version 10.0.16
```

## Paso 4: dominio común

📄 `src/Nous.Domain/Common/Entity.cs`
```csharp
namespace Nous.Domain.Common;

/// <summary>Base de todas las entidades del dominio.</summary>
public abstract class Entity
{
    public Guid Id { get; protected set; } = Guid.NewGuid();
}
```

📄 `src/Nous.Domain/Common/DomainException.cs`
```csharp
namespace Nous.Domain.Common;

/// <summary>Error de una regla de negocio. El middleware lo convierte en HTTP 400.</summary>
public class DomainException(string code, string message) : Exception(message)
{
    public string Code { get; } = code;
}
```

📄 `src/Nous.Application/Ports/Out/IClock.cs` (primer puerto de salida; sirve de ejemplo a los demás)
```csharp
namespace Nous.Application.Ports.Out;

/// <summary>Puerto de salida para la hora actual (permite probar casos de uso con una hora fija).</summary>
public interface IClock
{
    DateTimeOffset UtcNow { get; }
}
```

## Paso 5: adaptadores de salida

📄 `src/Nous.Adapters.Persistence/NousDbContext.cs`
```csharp
using Microsoft.EntityFrameworkCore;

namespace Nous.Adapters.Persistence;

public class NousDbContext(DbContextOptions<NousDbContext> options) : DbContext(options)
{
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasDefaultSchema("core");
        // Cada módulo agrega sus tablas con un IEntityTypeConfiguration en Configurations/<Módulo>/
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(NousDbContext).Assembly);
    }
}
```

📄 `src/Nous.Adapters.Persistence/DependencyInjection.cs`
```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;

namespace Nous.Adapters.Persistence;

public static class DependencyInjection
{
    public static IServiceCollection AddPersistence(this IServiceCollection services, string connectionString)
    {
        services.AddDbContext<NousDbContext>(options =>
            options.UseNpgsql(connectionString, npgsql => npgsql.MigrationsHistoryTable("__EFMigrationsHistory", "core")));
        return services;
    }
}
```

📄 `src/Nous.Adapters.External/Common/SystemClock.cs`
```csharp
using Nous.Application.Ports.Out;

namespace Nous.Adapters.External.Common;

public class SystemClock : IClock
{
    public DateTimeOffset UtcNow => DateTimeOffset.UtcNow;
}
```

📄 `src/Nous.Adapters.External/DependencyInjection.cs`
```csharp
using Microsoft.Extensions.DependencyInjection;
using Nous.Adapters.External.Common;
using Nous.Application.Ports.Out;

namespace Nous.Adapters.External;

public static class DependencyInjection
{
    public static IServiceCollection AddExternalAdapters(this IServiceCollection services)
    {
        services.AddSingleton<IClock, SystemClock>();
        return services;
    }
}
```

## Paso 6: módulos y Program.cs

Cada módulo tiene **su propio archivo de registro**. Así CS-2 y CS-3 nunca editan `Program.cs` y no hay conflictos.
CODEOWNERS ya asigna `Modules/Catalog/` a KevinGo24 y `Modules/Universities/` a juanjo2409.

📄 `src/Nous.Adapters.WebApi/Modules/Auth/AuthModule.cs`
```csharp
namespace Nous.Adapters.WebApi.Modules.Auth;

/// <summary>Registro del módulo Auth. Dueño: @ChrisOnfroy (CS-1). Solo el dueño edita este archivo.</summary>
public static class AuthModule
{
    public static IServiceCollection AddAuthModule(this IServiceCollection services)
    {
        // Aquí se registran los casos de uso y los adaptadores del módulo, por ejemplo:
        // services.AddScoped<IProgramRepository, EfProgramRepository>();
        return services;
    }
}
```

Crea igual `Modules/Catalog/CatalogModule.cs` (método `AddCatalogModule`, dueño @KevinGo24 CS-2) y
`Modules/Universities/UniversitiesModule.cs` (método `AddUniversitiesModule`, dueño @juanjo2409 CS-3), cambiando el nombre del módulo en el `namespace`, la clase y el método.

📄 `src/Nous.Adapters.WebApi/Program.cs`
```csharp
using Microsoft.EntityFrameworkCore;
using Nous.Adapters.External;
using Nous.Adapters.Persistence;
using Nous.Adapters.WebApi.Middlewares;
using Nous.Adapters.WebApi.Modules.Auth;
using Nous.Adapters.WebApi.Modules.Catalog;
using Nous.Adapters.WebApi.Modules.Universities;

var builder = WebApplication.CreateBuilder(args);

var connectionString = builder.Configuration.GetConnectionString("Default")
    ?? throw new InvalidOperationException("Falta ConnectionStrings:Default (ver .env.example)");

// Adaptadores de salida
builder.Services.AddPersistence(connectionString);
builder.Services.AddExternalAdapters();

// Módulos: UNA línea por módulo. Cada dueño edita solo su archivo en Modules/<Módulo>/
builder.Services.AddAuthModule();          // CS-1
builder.Services.AddCatalogModule();       // CS-2
builder.Services.AddUniversitiesModule();  // CS-3

// Adaptador de entrada (HTTP)
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
builder.Services.AddHealthChecks().AddDbContextCheck<NousDbContext>();
builder.Services.AddCors(options => options.AddDefaultPolicy(policy => policy
    .WithOrigins(builder.Configuration["WEB_URL"] ?? "http://localhost:3000")
    .AllowAnyHeader()
    .AllowAnyMethod()));

var app = builder.Build();

app.UseMiddleware<ErrorHandlingMiddleware>();

if (!app.Environment.IsProduction())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseCors();
app.MapControllers();
app.MapHealthChecks("/health");

// Aplica las migraciones pendientes al iniciar (esquema core)
using (var scope = app.Services.CreateScope())
{
    scope.ServiceProvider.GetRequiredService<NousDbContext>().Database.Migrate();
}

app.Run();

// Permite usar WebApplicationFactory<Program> en las pruebas de integración
public partial class Program;
```

## Paso 7: manejo de errores y configuración local

📄 `src/Nous.Adapters.WebApi/Middlewares/ErrorHandlingMiddleware.cs`
```csharp
using Microsoft.AspNetCore.Mvc;
using Nous.Domain.Common;

namespace Nous.Adapters.WebApi.Middlewares;

/// <summary>Convierte los errores en respuestas JSON (ProblemDetails) iguales para toda la API.</summary>
public class ErrorHandlingMiddleware(RequestDelegate next, ILogger<ErrorHandlingMiddleware> logger)
{
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await next(context);
        }
        catch (DomainException ex)
        {
            context.Response.StatusCode = StatusCodes.Status400BadRequest;
            await context.Response.WriteAsJsonAsync(new ProblemDetails { Status = 400, Type = ex.Code, Title = ex.Message });
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Error no controlado");
            context.Response.StatusCode = StatusCodes.Status500InternalServerError;
            await context.Response.WriteAsJsonAsync(new ProblemDetails { Status = 500, Title = "Error interno del servidor" });
        }
    }
}
```

📄 `src/Nous.Adapters.WebApi/appsettings.Development.json` (son los valores **locales** de `nous-infra/.env.example`, no secretos reales)
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ConnectionStrings": {
    "Default": "Host=localhost;Port=5432;Database=nous;Username=nous;Password=nous_local_123;Search Path=core"
  },
  "WEB_URL": "http://localhost:3000"
}
```

## Paso 8: proyectos de prueba y prueba de arquitectura

```bash
for t in Nous.Domain.Tests Nous.Application.Tests Nous.Adapters.Tests Nous.ArchitectureTests; do
  dotnet new xunit -o tests/$t --framework net10.0
  rm -f tests/$t/UnitTest1.cs
  dotnet sln nous-api-core.slnx add tests/$t
done
dotnet add tests/Nous.Domain.Tests reference src/Nous.Domain
dotnet add tests/Nous.Application.Tests reference src/Nous.Application
dotnet add tests/Nous.Adapters.Tests reference src/Nous.Adapters.WebApi
dotnet add tests/Nous.ArchitectureTests reference src/Nous.Domain src/Nous.Application src/Nous.Adapters.Persistence src/Nous.Adapters.External src/Nous.Adapters.WebApi
dotnet add tests/Nous.ArchitectureTests package NetArchTest.Rules --version 1.3.2
```

📄 `tests/Nous.ArchitectureTests/DependencyRulesTests.cs` (si alguien rompe la regla, el CI falla)
```csharp
using System.Reflection;
using NetArchTest.Rules;

namespace Nous.ArchitectureTests;

/// <summary>Verifica la regla de dependencias: Adaptadores -> Aplicación -> Dominio.</summary>
public class DependencyRulesTests
{
    private static readonly Assembly Domain = typeof(Nous.Domain.Common.Entity).Assembly;
    private static readonly Assembly Application = typeof(Nous.Application.Ports.Out.IClock).Assembly;

    [Fact]
    public void El_dominio_no_depende_de_nadie()
    {
        var result = Types.InAssembly(Domain).ShouldNot()
            .HaveDependencyOnAny("Nous.Application", "Nous.Adapters", "Microsoft.EntityFrameworkCore", "Microsoft.AspNetCore")
            .GetResult();

        Assert.True(result.IsSuccessful, Fallas(result));
    }

    [Fact]
    public void La_aplicacion_solo_depende_del_dominio()
    {
        var result = Types.InAssembly(Application).ShouldNot()
            .HaveDependencyOnAny("Nous.Adapters", "Microsoft.EntityFrameworkCore", "Microsoft.AspNetCore", "Npgsql")
            .GetResult();

        Assert.True(result.IsSuccessful, Fallas(result));
    }

    private static string Fallas(TestResult result) =>
        "Rompen la regla: " + string.Join(", ", result.FailingTypeNames ?? []);
}
```

📄 `tests/Nous.Domain.Tests/DomainExceptionTests.cs`
```csharp
using Nous.Domain.Common;

namespace Nous.Domain.Tests;

public class DomainExceptionTests
{
    [Fact]
    public void Guarda_el_codigo_y_el_mensaje()
    {
        var ex = new DomainException("program_incomplete", "Falta el costo");

        Assert.Equal("program_incomplete", ex.Code);
        Assert.Equal("Falta el costo", ex.Message);
    }
}
```

## Paso 9: probar todo

```bash
# 1. Base de datos (desde la carpeta nous-infra)
docker compose up -d postgres

# 2. Lo mismo que corre el CI
dotnet restore
dotnet format --verify-no-changes   # si falla: corre "dotnet format" y vuelve a probar
dotnet build -c Release             # debe decir 0 Warning(s)
dotnet test -c Release              # 3 pruebas en verde

# 3. Levantar la API
dotnet run --project src/Nous.Adapters.WebApi
```

Abre `http://localhost:<puerto>/health` (debe decir `Healthy`) y `http://localhost:<puerto>/swagger`.
El puerto aparece en la consola (`Now listening on...`).

> La primera vez verás en el log `Failed executing DbCommand` sobre `__EFMigrationsHistory`: es normal,
> EF Core busca la tabla de migraciones antes de crearla. Después se crea el esquema `core` solo.

Cuando todo pase:

```bash
git add -A
git commit -m "feat(api-core): base hexagonal con EF Core, Swagger, health y pruebas de arquitectura (#3)"
git push
gh pr ready                       # saca el PR de borrador
```

Pide la revisión a @KevinGo24 y avisa en el canal. Cuando se mergee, el tablero mueve la tarjeta sola a *Hecho*.

## Después de esta guía

| Siguiente | Qué |
|---|---|
| [#19](https://github.com/nous-edu/nous-api-core/issues/19) | Ya está casi hecho con el paso 8: agrega una prueba que verifique que los adaptadores no se usan desde el núcleo |
| [#4](https://github.com/nous-edu/nous-api-core/issues/4) | Dockerfile multi-stage (`sdk:10.0` para compilar, `aspnet:10.0` para ejecutar, puerto 8080) |
| [#6](https://github.com/nous-edu/nous-api-core/issues/6) | Login con JWT: crea `Domain/Users`, `Application/Auth` y `Adapters.External/Security`, y regístralos en `AuthModule.cs` |
