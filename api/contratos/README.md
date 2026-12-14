# Contratos de API (ejemplos JSON)

Esta carpeta es la **fuente de verdad** de lo que se envían los servicios entre sí.
Con estos archivos el frontend y el servicio Java trabajan con **datos simulados** sin esperar a que el
backend exista, y el backend sabe exactamente qué tiene que devolver.

> Los campos que empiezan con `_` (`_endpoint`, `_valores`) son explicaciones, no son parte de la respuesta.

## Endpoints y su archivo

| Endpoint | Servicio | Dueño | Lo consume | Archivo |
|---|---|---|---|---|
| `POST /api/auth/login` | api-core | CS-1 | web | [auth-login.json](auth-login.json) |
| `GET /api/careers` | api-core | CS-2 | web, recommender | [careers-search.json](careers-search.json) |
| `GET /api/careers/{slug}` | api-core | CS-2 | web | [career-detail.json](career-detail.json) |
| `GET /api/programs` | api-core | CS-2 | web | [programs-search.json](programs-search.json) |
| `GET /api/programs/{id}` | api-core | CS-2 | web | [program-detail.json](program-detail.json) |
| `GET /api/universities/{id}` · `GET /api/me/university` | api-core | CS-3 | web | [university-detail.json](university-detail.json) |
| `POST /api/programs/{id}/info-requests` | api-core | CS-3 | web | [info-request.json](info-request.json) |
| `GET /api/admin/universities` | api-core | CS-3 | web (admin) | [admin-universities.json](admin-universities.json) |
| `GET /api/test/questions` | recommender | JV-1 | web | [recommender-test-questions.json](recommender-test-questions.json) |
| `POST /api/test/attempts` | recommender | JV-1 | web | [recommender-test-attempt.json](recommender-test-attempt.json) |
| `POST /api/uploads/image` | notifications | LP | web | [notifications-upload.json](notifications-upload.json) |
| `POST /internal/emails` | notifications | LP | api-core | [notifications-email.json](notifications-email.json) |
| Errores de todos | todos | todos | todos | [error.json](error.json) |

La lista completa de rutas está en [02-arquitectura.md](../../02-arquitectura.md#contratos-de-api-resumen-v1).

## Reglas comunes

| Tema | Regla |
|---|---|
| Nombres de campos | `camelCase` en inglés (`costPerSemester`), igual que las entidades |
| Identificadores | UUID en texto, excepto preguntas y opciones del test (números) |
| Fechas | ISO 8601 en UTC: `2026-12-14T15:30:00Z` |
| Dinero | Pesos colombianos como número entero, sin decimales ni puntos: `7850000` |
| Enumeraciones | Texto exacto: `Presencial`, `Virtual`, `Hibrido`; `Publica`, `Privada`; `Pending`, `Approved`, `Rejected` |
| Listas paginadas | `{ items, page, pageSize, totalItems, totalPages }`; `page` empieza en 1, `pageSize` por defecto 20 y máximo 50 |
| Errores | Siempre `ProblemDetails`: `{ status, type, title }` (ver [error.json](error.json)); `type` es un código estable en inglés que el frontend puede usar |

## Formato del JWT (lo emite api-core, lo validan todos)

| Campo | Valor |
|---|---|
| Algoritmo | `HS256` |
| Llave | Los bytes UTF-8 de `JWT_SECRET` (mínimo 64 caracteres; el mismo valor en los 3 backends) |
| `iss` | `nous-api-core` (variable `JWT_ISSUER`) |
| `sub` | id del usuario (UUID) |
| `email` | correo del usuario |
| `role` | `Student`, `University` o `Admin` |
| `exp` | 8 horas después de emitido |
| Envío | Header `Authorization: Bearer <token>` |

## Cómo usarlos como datos simulados

**Frontend:** copia el bloque `response_200` a un archivo de `src/features/<feature>/mocks/` y haz que tu `api.ts`
lo devuelva mientras el endpoint real no exista. Cuando exista, solo cambias `api.ts`.

**Java:** el adaptador falso de `CareerCatalogPort` devuelve las carreras de `careers-search.json`.

**Bruno/Postman:** cada archivo tiene el `request` listo para pegar.

## Cómo cambiar un contrato

1. Propón el cambio en el issue del endpoint **antes** de programarlo y etiqueta a quien lo consume.
2. Actualiza el JSON aquí en el mismo PR que cambia el código (o antes).
3. Si el endpoint ya está en uso, el cambio debe ser compatible (agregar campos sí; renombrar o quitar, no) o se acuerda con el consumidor.
