# ADR-001: Un repositorio por servicio dentro de una organización

- **Estado**: Aceptado
- **Fecha**: 2026-12-10

## Contexto
Somos 6 personas con tres stacks distintos (3 C#, 2 Node, 1 Java). Queremos que cada uno tenga
una contribución clara y visible para su portafolio, y que cada stack tenga su propio CI.

## Opciones consideradas
1. **Monorepo** — un solo lugar, pero CI mezclado de tres lenguajes, más conflictos y permisos difíciles de separar.
2. **Un repo por servicio en una organización** — CI simple por stack, permisos por equipo, CODEOWNERS claro; requiere coordinar contratos entre repos.

## Decisión
Organización de GitHub con un repo por servicio, más `rumbo-docs` (documentación) y `rumbo-infra`
(entorno local y despliegue). Un único tablero de GitHub Projects agrupa los issues de todos los repos.

## Consecuencias
- Los contratos entre servicios se documentan en OpenAPI y en `02-arquitectura.md`.
- Para probar todo junto se usa Docker Compose desde `rumbo-infra`, con los repos clonados lado a lado.
