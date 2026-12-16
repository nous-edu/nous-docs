# 02 · Arquitectura

## Vista general

Arquitectura de **servicios pequeños por equipo**: cada stack del equipo es dueño de un servicio
con responsabilidades claras. Se comunican por **REST/JSON** y comparten un mismo **JWT** para la autenticación.
Por dentro, cada backend sigue **arquitectura hexagonal** (ver [03-arquitectura-hexagonal.md](03-arquitectura-hexagonal.md)).
Todo se publica en **Azure** (ver [09-despliegue.md](09-despliegue.md)).

```mermaid
flowchart LR
    U[Estudiante / Universidad / Admin] --> WEB

    subgraph Frontend
      WEB[nous-web<br/>Next.js · Node]
    end

    subgraph Backend
      CORE[nous-api-core<br/>ASP.NET Core · C#]
      REC[nous-recommender<br/>Spring Boot · Java]
      NOT[nous-notifications<br/>Express · Node]
    end

    WEB -- REST + JWT --> CORE
    WEB -- REST + JWT --> REC
    WEB -- subir logo + JWT --> NOT
    REC -- consulta carreras --> CORE
    CORE -- enviar correo x-api-key --> NOT

    CORE --> DB[(Azure Database for PostgreSQL<br/>esquema core)]
    REC --> DB2[(Azure Database for PostgreSQL<br/>esquema recommender)]
    NOT --> BLOB[Azure Blob Storage<br/>imágenes]
    NOT --> MAIL[Resend<br/>correos]
```

## Servicios

| Servicio | Responsabilidad | Stack | Puerto local |
|----------|-----------------|-------|--------------|
| **nous-api-core** | Usuarios y autenticación (emite el JWT), universidades, carreras, programas, búsqueda, favoritos, solicitudes de información, moderación admin | .NET 10, ASP.NET Core Web API, EF Core + Npgsql, FluentValidation, Swagger · hexagonal | 5080 |
| **nous-recommender** | Test vocacional (modelo RIASEC), cálculo del perfil, recomendación de carreras, historial | Java 21, Spring Boot 4, Spring Data JPA, Flyway, Spring Security (JWT) · hexagonal | 8081 |
| **nous-notifications** | Subida de imágenes (Azure Blob Storage), correos transaccionales y sus plantillas | Node.js 24, Express, TypeScript, Zod, Vitest, SDK de Azure Storage · hexagonal | 3001 |
| **nous-web** | Portal estudiante, portal universidad, panel admin | Next.js (App Router), TypeScript, Tailwind CSS · organizado por funcionalidades | 3000 |

### Reglas de arquitectura

1. **Cada servicio es dueño de sus datos.** Una sola base PostgreSQL con un **esquema por servicio**
   (`core`, `recommender`). Ningún servicio lee tablas de otro: si necesita datos, llama a su API.
2. **Autenticación única.** `nous-api-core` emite el JWT (HS256, secreto `JWT_SECRET`). Los demás
   servicios solo lo **validan** con el mismo secreto. El token lleva `sub` (id de usuario), `role`
   (`Student` | `University` | `Admin`) y `universityId` cuando aplica.
3. **Llamadas internas** entre servicios (ej. api-core → notifications) usan el header `x-api-key`
   con el secreto `INTERNAL_API_KEY`, nunca el JWT de un usuario.
4. **Contrato primero.** Antes de implementar un endpoint que otro equipo consume, se publica en
   OpenAPI (Swagger) y se acuerda en el issue. El frontend puede trabajar con datos simulados mientras tanto.
5. **Configuración por variables de entorno.** Nada de URLs, contraseñas o llaves en el código.
6. Todas las respuestas de error usan **ProblemDetails** (RFC 9457): `{ "status": 404, "type": "not_found", "title": "El recurso no existe" }`. Ver [api/contratos/error.json](api/contratos/error.json).

## Modelo de datos (esquema `core`)

```mermaid
erDiagram
    USER ||--o| UNIVERSITY : "administra (rol University)"
    USER ||--o{ FAVORITE : guarda
    USER ||--o{ INFO_REQUEST : envía
    UNIVERSITY ||--o{ PROGRAM : ofrece
    CAREER ||--o{ PROGRAM : "se ofrece como"
    PROGRAM ||--o{ FAVORITE : ""
    PROGRAM ||--o{ INFO_REQUEST : ""

    USER {
      uuid id PK
      string email UK
      string passwordHash
      string fullName
      string role "Student | University | Admin"
      string city
      datetime createdAt
    }
    UNIVERSITY {
      uuid id PK
      uuid ownerUserId FK
      string name
      string nit UK
      string type "Publica | Privada"
      string city
      string website
      string logoUrl
      string coverImageUrl
      string description
      bool highQualityAccreditation
      string status "Pending | Approved | Rejected"
    }
    CAREER {
      uuid id PK
      string name
      string slug UK
      string knowledgeArea "Ingeniería, Salud, Artes..."
      string riasecCodes "ej. IR, SA"
      string description
      string graduateProfile
      string jobField
    }
    PROGRAM {
      uuid id PK
      uuid universityId FK
      uuid careerId FK
      string title
      string level "Tecnico | Tecnologo | Profesional"
      string modality "Presencial | Virtual | Hibrido"
      string schedule "Diurna | Nocturna | Fin de semana"
      string city
      int durationSemesters
      decimal costPerSemester
      string sniesCode
      string admissionRequirements
      string curriculumUrl "pensum (enlace o PDF)"
      bool isPublished
    }
    FAVORITE {
      uuid userId FK
      uuid programId FK
    }
    INFO_REQUEST {
      uuid id PK
      uuid programId FK
      uuid studentId FK
      string message
      string phone
      string status "New | Contacted"
      datetime createdAt
    }
```

Esquema `recommender` (dueño: Java): `question`, `question_option` (con puntaje por área RIASEC),
`test_attempt` (userId, fecha, puntaje por área), `attempt_answer`.

## Contratos de API (resumen v1)

> El detalle vivo está en Swagger de cada servicio y en `api/` de este repo.

### nous-api-core
| Método | Ruta | Rol | Descripción |
|--------|------|-----|-------------|
| POST | `/api/auth/register` | público | Registro de estudiante |
| POST | `/api/auth/register-university` | público | Registro de universidad (queda Pending) |
| POST | `/api/auth/login` | público | Devuelve `{ token, user }` |
| GET | `/api/auth/me` | autenticado | Usuario actual |
| GET | `/api/careers?q=&area=&page=` | público | Buscar carreras |
| GET | `/api/careers/{slug}` | público | Detalle de carrera |
| GET | `/api/programs?careerId=&city=&modality=&type=&level=&maxCost=&sort=&page=` | público | Buscar programas |
| GET | `/api/programs/{id}` | público | Detalle de programa |
| GET | `/api/universities` · `/api/universities/{id}` | público | Universidades aprobadas |
| GET/POST/DELETE | `/api/me/favorites` | Student | Favoritos |
| POST | `/api/programs/{id}/info-requests` | Student | Solicitar información |
| GET/PUT | `/api/me/university` | University | Perfil de mi universidad |
| GET/POST/PUT/DELETE | `/api/me/university/programs` | University | Mis programas |
| GET | `/api/me/university/info-requests` | University | Solicitudes recibidas |
| GET | `/api/admin/universities?status=Pending` | Admin | Universidades por estado |
| POST | `/api/admin/universities/{id}/approve` · `/reject` | Admin | Moderación |
| POST/PUT/DELETE | `/api/admin/careers` | Admin | Catálogo de carreras |

### nous-recommender
| Método | Ruta | Rol | Descripción |
|--------|------|-----|-------------|
| GET | `/api/test/questions` | público | Preguntas del test |
| POST | `/api/test/attempts` | Student | Envía respuestas → `{ scores: {R,I,A,S,E,C}, topAreas, recommendedCareers[] }` |
| GET | `/api/test/attempts/me` | Student | Historial |

### nous-notifications
| Método | Ruta | Acceso | Descripción |
|--------|------|--------|-------------|
| POST | `/api/uploads/image` | JWT University/Admin | Sube imagen → `{ url }` |
| POST | `/internal/emails` | `x-api-key` | Envía correo `{ to, template, data }` |
| GET | `/health` | público | Estado |

## Decisiones registradas

Ver [adr/](adr/). Cualquier cambio a este documento que altere un contrato o una regla requiere un ADR.
