# ADR-002: Responsabilidad de cada stack

- **Estado**: Aceptado
- **Fecha**: 2026-12-10

## Contexto
Hay que repartir el sistema entre 3 desarrolladores C#, 2 Node y 1 Java, de forma que cada servicio
tenga un dueño y que la carga sea razonable.

## Decisión
- **C# (3)** → `rumbo-api-core`: el núcleo del negocio y la mayor parte de la lógica (auth, universidades,
  carreras, programas, búsqueda). Es el servicio más grande, por eso tiene más personas.
- **Node (2)** → `rumbo-web` (Next.js) y `rumbo-notifications` (Express). JavaScript/TypeScript es el
  lenguaje natural del frontend; el servicio de notificaciones da experiencia backend a un integrante Node.
- **Java (1)** → `rumbo-recommender`: un dominio acotado e independiente (test vocacional), adecuado
  para una sola persona y con valor propio para su portafolio.
- **PostgreSQL** para todos (un esquema por servicio), JWT HS256 compartido.

## Consecuencias
- api-core es una dependencia crítica: su contrato OpenAPI debe publicarse temprano (Sprint 1).
- JV-1 no debe quedar aislado: tiene pares de integración con CS-2 y ND-1.
