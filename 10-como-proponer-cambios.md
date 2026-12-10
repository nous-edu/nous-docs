# 10 · Cómo proponer cambios e ideas nuevas

El proyecto está pensado para **crecer**. Para que las ideas nuevas no rompan lo acordado, siguen este camino:

```mermaid
flowchart LR
  A[💡 Idea] --> B[Discussion<br/>categoría Ideas]
  B -- el equipo la discute<br/>y vota 👍 --> C{¿Se aprueba?}
  C -- sí --> D[Issue con etiqueta<br/>propuesta → Backlog]
  C -- cambia arquitectura<br/>o contratos --> E[ADR por PR<br/>en rumbo-docs/adr]
  E --> D
  C -- no / después --> F[Se deja en Fase 2<br/>09-roadmap.md]
  D --> G[Se prioriza en<br/>la planeación]
```

## 1. Una idea nueva (funcionalidad)
1. Abre una **Discussion** en `rumbo-docs` → categoría **Ideas**. Explica: qué problema resuelve, para qué rol, y qué tan grande crees que es.
2. El equipo comenta y reacciona con 👍 / 👎 durante la semana.
3. En la planeación se decide: **entra** (se crea issue con `propuesta` y va al Backlog), **fase 2** (se anota en el roadmap) o **no**.
4. Si cambia el alcance del MVP, se actualiza [01-vision-y-alcance.md](01-vision-y-alcance.md) por PR.

## 2. Un cambio técnico importante → ADR
Un **ADR** (*Architecture Decision Record*) es un documento corto que explica **qué se decidió y por qué**.
Se necesita cuando:
- Se agrega/cambia una tecnología, base de datos o plataforma.
- Se cambia un contrato entre servicios (endpoint, formato del JWT, etc.).
- Se agrega un servicio nuevo.

Pasos: copia [adr/000-plantilla.md](adr/000-plantilla.md) como `adr/NNN-titulo.md`, ábrelo por PR y
pide revisión de al menos un integrante de **cada** equipo afectado. Un ADR aprobado no se borra:
si luego cambia la decisión, se escribe uno nuevo que lo reemplaza.

## 3. Cambios a la documentación
Cualquiera puede mejorar los docs con un PR a `develop` en este repo. Cambios de forma (errores, claridad)
se aprueban rápido; cambios de reglas del equipo se comentan en la retrospectiva.

## 4. Agregar un integrante nuevo
1. Agregar su usuario en `config/members.csv` y ejecutar el script, o en GitHub: org → *Teams* → equipo → *Add member*.
2. Agregarlo en [03-equipo-y-responsabilidades.md](03-equipo-y-responsabilidades.md).
3. Que lea este repo y siga [07-entorno-local.md](07-entorno-local.md). Asígnale un issue `good first issue`.
