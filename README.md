# Rumbo · Documentación del proyecto

**Rumbo** es una plataforma de orientación vocacional para estudiantes que están terminando
grado 11. El estudiante busca una carrera (por ejemplo, *Ingeniería de Sistemas*) y ve qué
universidades la ofrecen, con costo, duración, modalidad, ciudad y requisitos. Las universidades
tienen su propio portal para publicar y mantener esa información.

> Este repositorio es la **fuente de verdad** del proyecto. Si algo no está aquí, no está acordado.
> Si cambia una decisión, se cambia aquí (por Pull Request, como el código).

## Índice

| # | Documento | Para qué sirve |
|---|-----------|----------------|
| 01 | [Visión y alcance](01-vision-y-alcance.md) | Qué construimos, para quién y qué entra en el MVP |
| 02 | [Arquitectura](02-arquitectura.md) | Servicios, tecnologías, modelo de datos y contratos de API |
| 03 | [Equipo y responsabilidades](03-equipo-y-responsabilidades.md) | Qué hace cada integrante |
| 04 | [Flujo de trabajo](04-flujo-de-trabajo.md) | Tablero, ramas, commits, Pull Requests, ceremonias |
| 05 | [Herramientas](05-herramientas.md) | Qué usamos y para qué |
| 06 | [Convenciones de código](06-convenciones-de-codigo.md) | Reglas por lenguaje |
| 07 | [Entorno local](07-entorno-local.md) | Cómo levantar todo en tu máquina |
| 08 | [Despliegue](08-despliegue.md) | Dónde y cómo se publica |
| 09 | [Roadmap](09-roadmap.md) | Sprints y entregables |
| 10 | [Cómo proponer cambios](10-como-proponer-cambios.md) | Nuevas ideas, ADRs y cambios de alcance |
| 11 | [Diseño de interfaz](11-diseno-ui.md) | Pantallas, componentes y estilo visual (basado en los mockups) |
| — | [Decisiones de arquitectura (ADR)](adr/) | Registro de decisiones importantes y su porqué |

## Repositorios de la organización

| Repo | Stack | Equipo dueño |
|------|-------|--------------|
| [rumbo-api-core](https://github.com/rumbo-edu/rumbo-api-core) | C# · ASP.NET Core 10 · EF Core · PostgreSQL | `dotnet` |
| [rumbo-web](https://github.com/rumbo-edu/rumbo-web) | Next.js · TypeScript · Tailwind | `node` |
| [rumbo-notifications](https://github.com/rumbo-edu/rumbo-notifications) | Node.js · Express · TypeScript | `node` |
| [rumbo-recommender](https://github.com/rumbo-edu/rumbo-recommender) | Java 21 · Spring Boot | `java` |
| [rumbo-infra](https://github.com/rumbo-edu/rumbo-infra) | Docker Compose · configuración de despliegue | `maintainers` |
| [rumbo-docs](https://github.com/rumbo-edu/rumbo-docs) | Markdown · Mermaid | todos |

**Tablero:** pestaña *Projects* de la organización → *Rumbo · Tablero del proyecto*.
**Ideas nuevas:** pestaña *Discussions* de este repo → categoría *Ideas*.
