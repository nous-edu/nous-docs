# 00 · Empieza aquí

Lee esta página completa antes que cualquier otra. En 10 minutos sabrás **qué construimos,
cómo está hecho, dónde se hace cada cosa y qué te toca a ti**.

## 1. Qué construimos (en 4 líneas)

**Nous** (del griego *νοῦς*: mente, entendimiento) es una plataforma web de orientación vocacional.
Un **estudiante** de grado 11 escribe una carrera (ej. *Ingeniería de Sistemas*) y ve qué universidades
la ofrecen, con costo, duración, modalidad y ciudad. Puede comparar, guardar, hacer un test vocacional
y pedir información. Cada **universidad** tiene un portal donde publica y mantiene sus programas.

## 2. Cómo está hecho (en 1 dibujo)

```mermaid
flowchart LR
  E[Estudiante / Universidad / Admin] --> WEB[nous-web<br/>Next.js]
  WEB --> CORE[nous-api-core<br/>C# .NET]
  WEB --> REC[nous-recommender<br/>Java Spring Boot]
  WEB --> NOT[nous-notifications<br/>Node.js]
  REC --> CORE
  CORE --> NOT
  CORE --> PG[(Azure Database<br/>for PostgreSQL)]
  REC --> PG
  NOT --> BLOB[Azure Blob Storage<br/>imágenes]
```

- **4 servicios**, uno por stack del equipo. Todos se publican en **Azure**.
- **Una base PostgreSQL** en Azure, con un **esquema por servicio** (`core`, `recommender`).
- Los 3 backends usan **arquitectura hexagonal** (puertos y adaptadores): la lógica de negocio
  no conoce la base de datos, ni HTTP, ni Azure. Ver [03-arquitectura-hexagonal.md](03-arquitectura-hexagonal.md).

## 3. Dónde se hace cada cosa

| Quiero... | Voy a... |
|-----------|----------|
| Ver qué tengo que hacer | Tablero: pestaña **Projects** de la org → filtro `assignee:@me` |
| Entender qué entra en el producto | [01-vision-y-alcance.md](01-vision-y-alcance.md) |
| Ver los endpoints y el modelo de datos | [02-arquitectura.md](02-arquitectura.md) |
| Saber en qué carpeta va mi código | [03-arquitectura-hexagonal.md](03-arquitectura-hexagonal.md) |
| Saber qué le toca a cada integrante | [04-equipo-y-responsabilidades.md](04-equipo-y-responsabilidades.md) |
| Crear una rama, hacer un commit o un PR | [05-flujo-de-trabajo.md](05-flujo-de-trabajo.md) |
| Saber qué herramienta usar | [06-herramientas.md](06-herramientas.md) |
| Saber cómo nombrar cosas, probar y no dejar huecos de seguridad | [07-convenciones-de-codigo.md](07-convenciones-de-codigo.md) |
| Correr el proyecto en mi PC | [08-entorno-local.md](08-entorno-local.md) |
| Publicar en Azure | [09-despliegue.md](09-despliegue.md) |
| Ver qué se entrega en cada sprint | [10-roadmap.md](10-roadmap.md) |
| Proponer una idea nueva | [11-como-proponer-cambios.md](11-como-proponer-cambios.md) |
| Ver cómo se ven las pantallas | [12-diseno-ui.md](12-diseno-ui.md) |
| Saber por qué se decidió algo | [adr/](adr/) |
| Reportar un bug o pedir algo | *Issues* del repo afectado → plantilla |
| Hacer una pregunta | *Discussions* de nous-docs → *Q&A*, o el canal del equipo |

## 4. Tu primer día (checklist)

- [ ] Acepta la invitación a la organización (llega a tu correo de GitHub).
- [ ] Lee esta página, [01](01-vision-y-alcance.md), [03](03-arquitectura-hexagonal.md) y [05](05-flujo-de-trabajo.md).
- [ ] Busca tu código (CS-1, ND-2, JV-1...) en [04-equipo-y-responsabilidades.md](04-equipo-y-responsabilidades.md).
- [ ] Instala lo de tu stack: [08-entorno-local.md](08-entorno-local.md).
- [ ] Conéctate a GitHub y clona los repos con la [guía de conexión](guias/GUIA-00-conectarse-a-github.md).
- [ ] Levanta la base de datos con Docker ([08-entorno-local.md](08-entorno-local.md)).
- [ ] Pide los valores del `.env` en el canal privado del equipo.
- [ ] Toma tu primer issue del Sprint 0 en el tablero, asígnatelo y muévelo a *En progreso*.
- [ ] Abre tu primer Pull Request hacia `develop`.

## 5. Las 7 reglas que no se rompen

1. Todo trabajo empieza con un **issue** en el tablero. Sin issue, no se programa.
2. Nunca se hace push directo a `main` ni a `develop`: siempre **rama + Pull Request + 1 aprobación**.
3. La **lógica de negocio va en el dominio y los casos de uso**, nunca en los controladores ni en los repositorios.
4. Si cambias un endpoint que otro equipo usa, **avisas antes** y actualizas el contrato (OpenAPI).
5. **Ningún secreto** (contraseñas, llaves, cadenas de conexión) en el código, issues, PRs o capturas.
6. Si estás bloqueado más de medio día, **lo dices** en el canal y marcas el issue con `bloqueado`.
7. Las decisiones grandes se escriben en un **ADR**. Si no está escrito, no está decidido.

## 6. Glosario

| Término | Significado |
|---------|-------------|
| **Carrera** | Concepto general del catálogo (*Ingeniería de Sistemas*). La administra el admin. |
| **Programa** | Una carrera ofrecida por una universidad concreta, con su costo, duración, ciudad, etc. |
| **Solicitud de información** | Mensaje de un estudiante a una universidad sobre un programa (un *lead*). |
| **RIASEC** | Modelo del test vocacional: Realista, Investigador, Artístico, Social, Emprendedor, Convencional. |
| **Dominio** | El núcleo del servicio: entidades y reglas de negocio. Sin frameworks. |
| **Caso de uso** | Una acción del sistema (*Buscar programas*, *Publicar programa*). Orquesta el dominio. |
| **Puerto** | Una interfaz que define cómo se entra al núcleo (entrada) o qué necesita de afuera (salida). |
| **Adaptador** | La implementación concreta de un puerto: un controlador REST, un repositorio con EF Core, un cliente de Azure Blob. |
| **ADR** | *Architecture Decision Record*: documento corto que explica una decisión y su porqué. |
| **Issue** | Una tarea, historia o bug en GitHub. |
| **PR** | *Pull Request*: propuesta de cambio de código que otro revisa antes de unirla. |
| **Milestone** | En este proyecto, un sprint. |
| **Staging** | Entorno de pruebas en Azure (rama `develop`). **Producción**: el real (rama `main`). |
