# 10 · Roadmap

Sprints de 1 semana (si el equipo decide 2 semanas, se ajusta aquí y en los milestones).
Cada sprint es un **milestone** en todos los repos; el detalle de tareas está en el tablero.

| Sprint | Objetivo | Entregable demostrable | CS-1 | CS-2 | CS-3 | ND-1 | ND-2 | JV-1 |
|--------|----------|------------------------|------|------|------|------|------|------|
| **0 · Setup y fundamentos** | Todos pueden trabajar | Repos con scaffold hexagonal y CI verde, compose local, suscripción de Azure lista, wireframes | Solución .NET hexagonal, pruebas de arquitectura, compose, cuenta Azure for Students | Seed y modelo inicial | Apoyo modelo | Scaffold Next.js, UI base, Figma | Scaffold notifications hexagonal, Figma | Scaffold Spring Boot hexagonal |
| **1 · Autenticación y modelo** | Usuarios con roles | Registro/login funcionando en staging (Azure) | JWT, roles, `provision.sh` y primer despliegue a Azure | Migraciones, seed de datos | Registro de universidad | Cliente HTTP y sesión | Pantallas login/registro | Diseño del test (spike + ADR) |
| **2 · Catálogo y búsqueda** | El estudiante encuentra carreras | Buscar *ingeniería de sistemas* y ver universidades | Revisión y apoyo | Carreras, programas, filtros | Detalle de universidad | Inicio, búsqueda, filtros, detalle | Detalle universidad (web) | Banco de preguntas |
| **3 · Portal de universidades** | La universidad publica sus datos | Universidad edita su perfil y crea un programa visible en la búsqueda | Políticas de autorización | Apoyo filtros/OpenAPI | Portal, CRUD programas, admin, favoritos | Favoritos | Portal universidad, admin, subida de logo | Endpoint de respuestas y perfil |
| **4 · Test y notificaciones** | El sistema orienta y conecta | Estudiante hace el test, recibe recomendaciones y pide información | Integración entre servicios | Endpoint de carreras por área | Solicitudes de info + correos | UI del test, comparador | Correos y plantillas | Recomendaciones e historial |
| **5 · Despliegue, QA y demo** | Producto listo | Producción estable en Azure y demo final | Release a producción en Azure, alertas de costo | Pruebas de integración | Pruebas de integración | Responsive y SEO | Pruebas y pulido | Pruebas unitarias |

## Fase 2 (ideas, no comprometidas)

Se priorizan después del MVP mediante [11-como-proponer-cambios.md](11-como-proponer-cambios.md):
- Reseñas y calificaciones de programas por egresados.
- Becas y fechas de inscripción con recordatorios.
- Importar datos oficiales del SNIES.
- Estadísticas para universidades (visitas a sus programas, solicitudes por mes).
- Chat estudiante–universidad.
- App móvil.
