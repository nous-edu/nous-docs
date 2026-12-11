# 05 · Flujo de trabajo

## 1. Metodología

Scrum ligero con **sprints de 1 semana** (ajustable en grupo) y un tablero Kanban en GitHub Projects.

| Ceremonia | Cuándo | Duración | Qué se hace |
|-----------|--------|----------|-------------|
| **Planeación** | Primer día del sprint | 45 min | Se eligen issues del Backlog → *Por hacer*, se estiman y se asignan |
| **Daily** | Todos los días | 15 min | ¿Qué hice? ¿Qué haré? ¿Qué me bloquea? (si no hay reunión, se escribe en el canal `#daily`) |
| **Revisión (demo)** | Último día | 30 min | Cada uno muestra lo que mergeó, funcionando en staging |
| **Retrospectiva** | Último día | 20 min | Qué funcionó, qué no, qué cambiamos. Las acciones se anotan como issues |

## 2. El tablero (GitHub Projects)

Pestaña **Projects** de la organización → *Nous · Tablero del proyecto*. Contiene los issues de **todos** los repos.

| Columna | Significa | Quién mueve la tarjeta |
|---------|-----------|------------------------|
| **Backlog** | Existe, pero aún no se priorizó | Cualquiera crea; el equipo prioriza en la planeación |
| **Por hacer** | Comprometido para este sprint | Facilitador en la planeación |
| **En progreso** | Alguien está trabajando (máximo **2** tarjetas por persona) | El responsable al empezar |
| **En revisión** | Hay un PR abierto | Automático al abrir el PR enlazado, o el responsable |
| **Hecho** | Mergeado en `develop` y cumple la Definición de Hecho | Automático al cerrar el issue |

**Vistas del tablero** (pestañas arriba del proyecto):
- **Tablero**: Kanban por Status con los issues abiertos. Es la vista del día a día.
- **Mis tareas**: solo lo asignado a ti (`assignee:@me`). Ábrela al empezar el día.
- **Por sprint**: tabla agrupada por *Milestone*. Se usa en la planeación.
- **Por repo**: tabla agrupada por *Repository*, para ver la carga de cada servicio.
- **Bloqueados y prioridad alta**: lo que hay que destrabar primero. Se revisa en la daily.
- **Roadmap**: línea de tiempo por *Milestone* (sprints).

**Automatizaciones** (proyecto → `...` → *Workflows*, activadas):
- *Item added to project* → **Backlog**
- *Pull request linked to issue* → **En revisión**
- *Pull request merged* → **Hecho**
- *Item closed* → **Hecho**
- *Auto-close issue* → al mover a **Hecho** se cierra el issue
- *Auto-add sub-issues to project*

Para que el PR mueva la tarjeta, enlázalo al issue con `Closes #<n>` en la descripción.

> Si el script no pudo renombrar las columnas: proyecto → *Settings* → campo *Status* →
> editar opciones: `Backlog`, `Por hacer`, `En progreso`, `En revisión`, `Hecho`.

### Cómo escribir un buen issue
- Usa las plantillas (feature, bug, tarea). Título en infinitivo: *"Filtrar programas por ciudad"*.
- Criterios de aceptación **verificables**.
- Etiquetas: tipo (`feature`, `bug`, `tarea`, `docs`, `devops`, `spike`) + prioridad.
- Milestone = sprint. Campo *Estimación* en puntos: 1 (trivial), 2, 3, 5, 8 (si es más de 8, divídelo).
- Si depende de otro repo, enlázalo: *"Depende de rumbo-edu/nous-api-core#12"*.

## 3. Ramas (Git Flow simplificado)

```
main      ← producción. Solo recibe merges desde develop (release) o hotfix/*
develop   ← integración y staging. Rama por defecto. Aquí llegan los PRs
feature/<n>-<desc>   ← trabajo nuevo, sale de develop
fix/<n>-<desc>       ← corrección, sale de develop
hotfix/<desc>        ← urgente en producción, sale de main y vuelve a main y develop
```

`<n>` es el número del issue. Ej: `feature/14-login-jwt`, `fix/31-paginacion-programas`.

```bash
git switch develop && git pull
git switch -c feature/14-login-jwt
# ... trabajas y haces commits ...
git push -u origin feature/14-login-jwt
gh pr create --base develop --fill    # o desde la web
```

Mantén tu rama al día: `git fetch origin && git rebase origin/develop` (o `git merge origin/develop`).

## 4. Commits — Conventional Commits

```
<tipo>(<alcance opcional>): <descripción en minúscula, imperativo>
```

| Tipo | Uso |
|------|-----|
| `feat` | Funcionalidad nueva |
| `fix` | Corrección de bug |
| `refactor` | Cambio interno sin cambiar comportamiento |
| `test` | Pruebas |
| `docs` | Documentación |
| `chore` | Dependencias, configuración |
| `ci` | Pipelines |
| `style` | Formato |

Ejemplos: `feat(auth): agrega login con JWT`, `fix(programs): corrige filtro por costo máximo`.

## 5. Pull Requests

1. Siempre hacia `develop`. Usa la plantilla y escribe `Closes #<n>` (cierra el issue al mergear).
2. PR **pequeño**: idealmente menos de 400 líneas. Si es grande, divídelo.
3. CI en verde antes de pedir revisión.
4. **1 aprobación mínima**. El revisor lo asigna CODEOWNERS automáticamente o lo pides tú.
5. Se mergea con **Squash and merge**. Lo mergea el autor después de la aprobación.

### Cómo revisar un PR
- ¿Cumple los criterios de aceptación del issue?
- ¿Se entiende el código? ¿Nombres claros?
- ¿Hay pruebas para la lógica importante?
- ¿Rompe algún contrato que usa otro equipo?
- Comentarios amables y concretos. Usa *Suggest changes* para proponer código.
- Revisa en menos de **24 horas**.

## 6. Releases

Al final de cada sprint, el maintainer abre un PR `develop → main` llamado `release: sprint N`
(merge commit, no squash) y crea un *tag* `v0.N.0` con notas de la versión
(`gh release create v0.N.0 --generate-notes`). El merge a `main` despliega a producción.

## 7. Definición de Listo (antes de empezar un issue)
- Tiene criterios de aceptación claros.
- Las dependencias con otros repos están identificadas.
- Si tiene interfaz, existe el diseño en Figma.

## 8. Definición de Hecho (para mover a *Hecho*)
- Cumple todos los criterios de aceptación.
- PR revisado y aprobado, CI en verde, mergeado en `develop`.
- Pruebas para la lógica de negocio.
- Desplegado en staging y probado.
- Documentación actualizada (Swagger/README/nous-docs) si aplica.
