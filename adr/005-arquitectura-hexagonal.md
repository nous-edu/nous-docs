# ADR-005: Arquitectura hexagonal en los backends

- **Estado**: Aceptado
- **Fecha**: 2026-12-10

## Contexto
Tenemos tres backends en tres lenguajes y seis personas que deben poder leer el código de los demás.
Queremos lógica de negocio fácil de probar y poder cambiar infraestructura (base de datos, nube, correo)
sin reescribir el negocio.

## Opciones consideradas
1. **Capas tradicionales (Controller → Service → Repository)** — simple, pero la lógica tiende a acoplarse a la base y al framework.
2. **Hexagonal (puertos y adaptadores)** — el núcleo no depende de nada externo; un poco más de archivos al inicio.
3. **Clean Architecture completa** — similar a hexagonal pero con más capas y conceptos; demasiado para el tamaño del proyecto.

## Decisión
**Hexagonal** en rumbo-api-core, rumbo-recommender y rumbo-notifications, con la **misma estructura conceptual**
(dominio, aplicación con puertos de entrada/salida, adaptadores de entrada/salida, raíz de composición)
en los tres lenguajes. El frontend se organiza por funcionalidades y aísla el acceso HTTP.
Detalle y ejemplos en [03-arquitectura-hexagonal.md](../03-arquitectura-hexagonal.md).

## Consecuencias
- Los casos de uso se prueban sin base de datos, con puertos falsos.
- Pruebas automáticas de arquitectura (NetArchTest, ArchUnit, dependency-cruiser) bloquean PRs que rompan la regla.
- Más archivos por funcionalidad: se acepta a cambio de claridad. En rumbo-api-core el trabajo se reparte por módulo vertical.
