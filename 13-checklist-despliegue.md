# 13 · Checklist de despliegue

Lista para recorrer **antes** y **después** de cada release a producción (`develop → main`).
La hace el responsable de Azure (LP) junto con el **QA del sprint** (ver roles rotativos en
[04-equipo-y-responsabilidades.md](04-equipo-y-responsabilidades.md#6-roles-rotativos-cambian-cada-sprint)).
El cómo se despliega está en [09-despliegue.md](09-despliegue.md); aquí solo está **qué revisar**.

Copia esta lista en la descripción del PR de release y marca cada punto.

## 1. Antes del release

### Código y pruebas
- [ ] Todas las tarjetas del sprint están en *Hecho* en el tablero.
- [ ] El CI está en verde en `develop` en los 4 repos de servicios.
- [ ] El QA del sprint probó en **staging** el flujo del estudiante y el de la universidad.
- [ ] No hay PRs abiertos que deban entrar en este release.

### Base de datos
- [ ] Las migraciones nuevas (EF Core en api-core, Flyway en recommender) se revisaron en su PR.
- [ ] Ninguna migración borra o renombra columnas con datos. Si lo hace, hay un plan acordado.
- [ ] Ninguna migración de Flyway ya aplicada fue modificada (Flyway fallaría por *checksum*).

### Secretos y configuración
- [ ] No hay secretos en el código: `git log -p origin/main..origin/develop | grep -iE "password|secret|api[_-]?key"` no muestra valores reales.
- [ ] `JWT_SECRET` de producción tiene 64+ caracteres, es **igual** en los 3 backends y **distinto** del de staging.
- [ ] `WEB_URL` (CORS) en los backends es exactamente la URL de la web de producción, sin `*`.
- [ ] Las variables `NEXT_PUBLIC_*_PROD` del repo nous-web apuntan a las URLs de producción.
- [ ] Si hay variables nuevas en este sprint, están en Azure (*Web App → Variables de entorno*) y en los `.env.example`.

### Costos
- [ ] La alerta de presupuesto de Azure sigue activa y el gasto del mes está dentro de lo esperado.

## 2. Durante el release

- [ ] Un PR `release: sprint N` de `develop → main` por cada repo con cambios, aprobado por un maintainer.
- [ ] Orden de merge: **api-core → recommender → notifications → web** (los que proveen datos primero).
- [ ] Cada workflow `deploy` terminó en verde (*Actions*).

## 3. Después del release (prueba de humo)

### Salud de los servicios
- [ ] api-core: `GET /health` responde `Healthy`.
- [ ] recommender: `GET /actuator/health` responde `"status":"UP"`.
- [ ] notifications: `GET /health` responde OK.
- [ ] web: la página de inicio carga en menos de 3 segundos.

### Flujo del estudiante
- [ ] Registro y login de un estudiante nuevo.
- [ ] Buscar "Ingeniería de Sistemas", filtrar por ciudad y abrir el detalle de un programa.
- [ ] Guardar un programa en favoritos y verlo en *Mis favoritos*.
- [ ] Responder el test vocacional y ver carreras recomendadas.
- [ ] Enviar una solicitud de información.

### Flujo de la universidad y admin
- [ ] Registro de una universidad: queda *pendiente* y **no** aparece en búsquedas.
- [ ] El admin la aprueba y llega el correo de aprobación.
- [ ] La universidad sube su logo, crea un programa, lo publica y aparece en la búsqueda.
- [ ] La universidad ve la solicitud de información y llega el correo de aviso.

### Seguridad básica
- [ ] Una ruta protegida sin token responde `401`, y con el rol equivocado responde `403`.
- [ ] Swagger **no** está disponible en producción (solo en staging).
- [ ] Los logs de Application Insights no muestran contraseñas, tokens ni llaves.

## 4. Cerrar el release

- [ ] `gh release create v0.N.0 --generate-notes` en cada repo desplegado.
- [ ] URLs actualizadas en [09-despliegue.md §8](09-despliegue.md#8-urls) si cambiaron.
- [ ] Avisar en el canal: versión, qué entró y cualquier problema conocido.

## Si algo falla

1. **No** hagas cambios directos en Azure para "arreglarlo rápido".
2. Vuelve a la versión anterior: *Actions → deploy → Re-run* sobre el commit anterior de `main`.
3. Abre un issue `bug` con la etiqueta `prioridad:alta` y una rama `hotfix/<n>-descripcion` desde `main`.
4. Tras el arreglo, mergea el hotfix en `main` **y** en `develop`.
