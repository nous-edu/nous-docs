# Nous · Documentación del proyecto

**Nous** (del griego *νοῦς*: mente, entendimiento) es una plataforma de orientación vocacional para estudiantes que están terminando
grado 11. El estudiante busca una carrera (por ejemplo, *Ingeniería de Sistemas*) y ve qué
universidades la ofrecen, con costo, duración, modalidad, ciudad y requisitos. Las universidades
tienen su propio portal para publicar y mantener esa información.

> Este repositorio es la **fuente de verdad** del proyecto. Si algo no está aquí, no está acordado.
> Si cambia una decisión, se cambia aquí (por Pull Request, como el código).

## Índice

**¿Eres nuevo? Empieza por [00-empieza-aqui.md](00-empieza-aqui.md)** y conéctate con la [guía de conexión a GitHub](guias/GUIA-00-conectarse-a-github.md).

| # | Documento | Para qué sirve |
|---|-----------|----------------|
| | **Entender el proyecto** | |
| 00 | [Empieza aquí](00-empieza-aqui.md) | Resumen, mapa de "dónde se hace cada cosa", primer día, reglas y glosario |
| 01 | [Visión y alcance](01-vision-y-alcance.md) | Qué construimos, para quién y qué entra en el MVP |
| 02 | [Arquitectura del sistema](02-arquitectura.md) | Servicios, modelo de datos y contratos de API |
| 03 | [Arquitectura hexagonal](03-arquitectura-hexagonal.md) | Cómo se organiza el código por dentro, carpeta por carpeta, con ejemplo |
| — | [Contratos de API](api/contratos/) | Ejemplos JSON de cada endpoint, formato del JWT y de los errores |
| 12 | [Diseño de interfaz](12-diseno-ui.md) | Pantallas, componentes y estilo visual |
| | **Trabajar en equipo** | |
| 04 | [Equipo y responsabilidades](04-equipo-y-responsabilidades.md) | Qué hace cada integrante y en qué carpetas |
| 05 | [Flujo de trabajo](05-flujo-de-trabajo.md) | Tablero, ramas, commits, Pull Requests, ceremonias |
| 06 | [Herramientas](06-herramientas.md) | Qué usamos y para qué |
| 07 | [Convenciones, pruebas y seguridad](07-convenciones-de-codigo.md) | Reglas por lenguaje, qué probar, checklist de seguridad |
| — | [Guías paso a paso](guias/) | De cero a PR en las tareas que bloquean a otros, con código probado |
| 10 | [Roadmap](10-roadmap.md) | Sprints y entregables |
| 11 | [Cómo proponer cambios](11-como-proponer-cambios.md) | Ideas nuevas, ADRs y cambios de alcance |
| | **Ejecutar y publicar** | |
| 08 | [Entorno local](08-entorno-local.md) | Cómo levantar todo en tu máquina |
| 09 | [Despliegue en Azure](09-despliegue.md) | Recursos, costos, CI/CD, variables y base de datos |
| 13 | [Checklist de despliegue](13-checklist-despliegue.md) | Qué revisar antes y después de cada release |
| — | [Decisiones (ADR)](adr/) | Qué se decidió y por qué |

## Repositorios de la organización

| Repo | Stack | Equipo dueño |
|------|-------|--------------|
| [nous-api-core](https://github.com/nous-edu/nous-api-core) | C# · ASP.NET Core 10 · EF Core · PostgreSQL · hexagonal | `dotnet` |
| [nous-web](https://github.com/nous-edu/nous-web) | Next.js · TypeScript · Tailwind | `node` |
| [nous-notifications](https://github.com/nous-edu/nous-notifications) | Node.js · Express · TypeScript · hexagonal | `node` |
| [nous-recommender](https://github.com/nous-edu/nous-recommender) | Java 21 · Spring Boot 4 · hexagonal | `java` |
| [nous-infra](https://github.com/nous-edu/nous-infra) | Docker Compose · scripts de Azure | `maintainers` |
| [nous-docs](https://github.com/nous-edu/nous-docs) | Markdown · Mermaid | todos |

**Tablero:** pestaña *Projects* de la organización → *Nous · Tablero del proyecto*.
**Ideas nuevas:** pestaña *Discussions* de este repo → categoría *Ideas*.
