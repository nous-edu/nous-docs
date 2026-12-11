# 10 · Roadmap

Sprints de 1 semana (si el equipo decide 2 semanas, se ajusta aquí y en los milestones).
Cada sprint es un **milestone** en todos los repos; el detalle de tareas está en el tablero.

| Sprint | Objetivo | Entregable demostrable | LP @leonardo-200224 | CS-1 @ChrisOnfroy | CS-2 @KevinGo24 | CS-3 @juanjo2409 | ND-1 @rodriguezvjhona-droid | JV-1 @IsaacRG5 |
|--------|----------|------------------------|----|------|------|------|------|------|
| **0 · Setup y fundamentos** | Todos pueden trabajar | Repos con esqueleto hexagonal y CI verde, compose local, suscripción de Azure lista, wireframes | Cuenta Azure y alerta de presupuesto, esqueleto de notifications, compose, Figma | Esqueleto .NET hexagonal (días 1-2), pruebas de arquitectura | Datos de ejemplo y diseño del catálogo | Diseño de entidades de universidad | Esqueleto Next.js, UI base, Figma | Esqueleto Spring Boot hexagonal |
| **1 · Autenticación y modelo** | Usuarios con roles | Registro/login funcionando en staging (Azure) | `provision.sh` y primer despliegue a Azure | JWT, roles, políticas | Migraciones y seed del catálogo | Registro de universidad | Cliente HTTP, sesión, login y registro | Diseño del test (spike + ADR) |
| **2 · Catálogo y búsqueda** | El estudiante encuentra carreras | Buscar *ingeniería de sistemas* y ver universidades | Subida de imágenes (Blob) | Revisión y apoyo | Carreras, programas, filtros, OpenAPI | Detalle de universidad | Inicio, búsqueda, filtros, detalle | Banco de preguntas |
| **3 · Portal de universidades** | La universidad publica sus datos | Universidad edita su perfil y crea un programa visible en la búsqueda | Portal universidad y panel admin (web) | Autorización por propiedad | Apoyo filtros | Portal, CRUD programas, admin, favoritos | Favoritos | Endpoint de respuestas y perfil |
| **4 · Test y notificaciones** | El sistema orienta y conecta | Estudiante hace el test, recibe recomendaciones y pide información | Correos y plantillas | Integración entre servicios | Carreras por área | Solicitudes de información + correos | UI del test, comparador | Recomendaciones e historial |
| **5 · Despliegue, QA y demo** | Producto listo | Producción estable en Azure y demo final | Release a producción, alertas de costo, demo | Pruebas de integración | Pruebas de integración | Pruebas de integración | Responsive y SEO | Pruebas unitarias |

## Fase 2 (ideas, no comprometidas)

Se priorizan después del MVP mediante [11-como-proponer-cambios.md](11-como-proponer-cambios.md):
- Reseñas y calificaciones de programas por egresados.
- Becas y fechas de inscripción con recordatorios.
- Importar datos oficiales del SNIES.
- Estadísticas para universidades (visitas a sus programas, solicitudes por mes).
- Chat estudiante–universidad.
- App móvil.
