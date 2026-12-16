# 09 · Despliegue en Azure

Decisión registrada en [adr/004-despliegue-en-azure.md](adr/004-despliegue-en-azure.md).

## 1. Entornos

| Entorno | Rama | Dónde corre | Base de datos | Se despliega |
|---------|------|-------------|---------------|--------------|
| **Local** | tu rama | Tu PC (Docker) | PostgreSQL en Docker | `docker compose` |
| **Staging** | `develop` | Azure App Service, plan **F1 (gratis)** | `nous_stg` en Azure PostgreSQL | Automático al mergear en `develop` |
| **Producción** | `main` | Azure App Service, plan **B1** | `nous_prod` en Azure PostgreSQL | Automático al mergear el release en `main` |

## 2. Recursos de Azure

```mermaid
flowchart TB
  subgraph GH[GitHub]
    D[develop] --> GA[GitHub Actions<br/>deploy.yml]
    M[main] --> GA
  end
  subgraph AZ[Azure · grupo de recursos rg-nous]
    subgraph STG[Plan asp-nous-stg · F1 gratis]
      W1[web-stg] & C1[api-stg] & J1[recommender-stg] & N1[notifications-stg]
    end
    subgraph PRD[Plan asp-nous-prod · B1]
      W2[web-prod] & C2[api-prod] & J2[recommender-prod] & N2[notifications-prod]
    end
    PG[(Azure Database for PostgreSQL<br/>Flexible Server · B1ms<br/>nous_stg · nous_prod)]
    ST[Storage Account<br/>Blob: images-stg · images-prod]
    AI[Application Insights<br/>logs y errores]
  end
  GA -- publish profile --> STG
  GA -- publish profile --> PRD
  C1 & J1 --> PG
  C2 & J2 --> PG
  N1 & N2 --> ST
```

| Recurso | Nombre | Para qué | Costo aproximado* |
|---------|--------|----------|-------------------|
| Grupo de recursos | `rg-nous` | Agrupa todo; borrarlo borra todo | — |
| App Service Plan Linux **F1** | `asp-nous-stg` | Los 4 servicios de staging | Gratis (60 min de CPU/día, se duerme) |
| App Service Plan Linux **B1** | `asp-nous-prod` | Los 4 servicios de producción | ~USD 13/mes |
| 8 Web Apps | `app-nous-<servicio>-<stg/prod>-<sufijo>` | Un servicio por entorno | Incluido en el plan |
| Azure Database for PostgreSQL Flexible Server **B1ms**, 32 GB | `psql-nous-<sufijo>` | Bases `nous_stg` y `nous_prod`, cada una con esquemas `core` y `recommender` | Gratis 12 meses en servicios gratuitos de la cuenta; luego ~USD 15/mes |
| Storage Account | `stnous<sufijo>` | Logos y portadas de universidades (Blob) | Centavos |
| Application Insights | `appi-nous` | Logs, errores y tiempos de respuesta | Gratis hasta 5 GB/mes |

\* Precios de referencia: verifícalos en la calculadora de Azure antes de crear. Con **Azure for Students**
(USD 100 de crédito, sin tarjeta) esto alcanza para varios meses. **Configura una alerta de presupuesto**
en *Cost Management* (por ejemplo USD 20/mes) para que nadie se lleve sorpresas.

## 3. Quién administra Azure

- **Una sola suscripción** (Azure for Students del líder del proyecto, @leonardo-200224). Esa persona es la única
  que entra al portal a crear o borrar recursos.
- El resto del equipo **no necesita entrar a Azure**: despliega haciendo merge en GitHub. Los logs se ven en
  Application Insights (se pueden compartir accesos de lectura si el directorio de la cuenta lo permite).

## 4. Crear la infraestructura (una sola vez)

Responsable: LP (@leonardo-200224). Script: [`nous-infra/azure/provision.sh`](https://github.com/nous-edu/nous-infra/blob/develop/azure/provision.sh).

```bash
# Requisitos: Azure CLI (az) y GitHub CLI (gh) con sesión iniciada
az login
cd nous-infra/azure
cp provision.env.example provision.env    # completar: región, sufijo único, contraseña de PostgreSQL
./provision.sh
```

El script:
1. Crea el grupo de recursos, los dos planes, las 8 Web Apps, PostgreSQL con sus dos bases, el Storage con sus contenedores.
2. Configura las variables de entorno de cada Web App (cadenas de conexión, JWT, URLs entre servicios).
3. Guarda en cada repo de GitHub los **secretos** `AZURE_PUBLISH_PROFILE_STAGING` / `_PROD` y las **variables**
   `AZURE_APP_NAME_STAGING` / `_PROD`, que usa el workflow `deploy.yml`.

> Las suscripciones de estudiante a veces solo permiten ciertas regiones. Si la creación falla por
> *policy*, prueba otra región (`eastus2`, `centralus`, `brazilsouth`...).

## 5. Cómo se despliega (CI/CD)

Cada repo de servicio tiene `.github/workflows/deploy.yml`:

| Evento | Qué pasa |
|--------|----------|
| Merge en `develop` | Compila y publica en la Web App de **staging** |
| Merge en `main` (release) | Compila y publica en la Web App de **producción** |
| *Run workflow* manual | Igual, según la rama elegida |

Si el repo aún no tiene código o Azure aún no está configurado, el workflow se salta solo (no falla).

| Servicio | Qué se publica | Comando de inicio en App Service |
|----------|----------------|----------------------------------|
| api-core | `dotnet publish` del proyecto `Nous.Adapters.WebApi` | Automático (.NET) |
| recommender | El `.jar` de `./mvnw package` | Automático (Java SE), `SERVER_PORT=80` |
| notifications | `dist/` + `node_modules` de producción | `node dist/index.js` |
| web | Salida `standalone` de Next.js | `node server.js` |

Las **migraciones** se aplican al arrancar: EF Core (`Database.Migrate()` en api-core) y Flyway (recommender).

## 6. Variables de entorno

Se configuran en Azure (*Web App → Configuración → Variables de entorno*); el script las deja listas.
Localmente van en `.env` (nunca en git).

| Variable | Servicios | Valor |
|----------|-----------|-------|
| `ConnectionStrings__Default` | api-core | `Host=psql-...postgres.database.azure.com;Database=nous_stg;Username=...;Password=...;Ssl Mode=Require;Search Path=core` |
| `SPRING_DATASOURCE_URL` / `_USERNAME` / `_PASSWORD` | recommender | `jdbc:postgresql://psql-...:5432/nous_stg?sslmode=require&currentSchema=recommender` |
| `JWT_SECRET` | api-core, recommender, notifications | Aleatorio de 64+ caracteres, **igual en los tres**, distinto en staging y producción |
| `JWT_ISSUER` | los tres | `nous-api-core` |
| `INTERNAL_API_KEY` | api-core, notifications | Llave para llamadas internas |
| `WEB_URL` | backends | URL de la web (CORS) |
| `CORE_API_URL` | recommender | URL de api-core |
| `NOTIFICATIONS_URL` | api-core | URL de notifications |
| `AZURE_STORAGE_CONNECTION_STRING`, `AZURE_STORAGE_CONTAINER` | notifications | Storage Account y `images-stg` / `images-prod` |
| `RESEND_API_KEY`, `MAIL_FROM` | notifications | Proveedor de correo |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | todos | Logs |
| `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_RECOMMENDER_URL`, `NEXT_PUBLIC_NOTIFICATIONS_URL` | web | Se leen **al compilar**: están como *variables* del repo nous-web en GitHub (`*_STAGING` / `*_PROD`) |

## 7. Base de datos en Azure

- **Un servidor**, dos bases (`nous_stg`, `nous_prod`). Cada base tiene los esquemas `core` (api-core) y `recommender` (Java).
- Conexión siempre con **SSL** (`Ssl Mode=Require` / `sslmode=require`).
- **Un usuario por servicio y ambiente**, dueño solo de su esquema: `nous_core_stg` / `nous_core_prod` (esquema `core`) y `nous_recommender_stg` / `nous_recommender_prod` (esquema `recommender`). Las apps nunca usan el administrador; ese queda solo para `provision.sh` y para LP. Las claves las genera `provision.sh` y van directo a la configuración de cada Web App.
- Las migraciones no deben ejecutar `CREATE SCHEMA` sin comprobar antes si existe: el esquema ya lo crea `provision.sh` y el usuario del servicio no tiene permiso para crear esquemas.
- Firewall: permitido el acceso desde servicios de Azure. Para conectarte desde tu PC con DBeaver/pgAdmin,
  LP agrega tu IP: `az postgres flexible-server firewall-rule create ...` (y la quita al terminar).
- **Backups** automáticos de 7 días incluidos. Antes de un release con migraciones que borren o renombren columnas,
  revisarlas en el PR con cuidado.
- Nunca se trabaja contra `nous_prod` desde local.

## 8. URLs

| Servicio | Staging | Producción |
|----------|---------|------------|
| web | _pendiente_ | _pendiente_ |
| api-core (Swagger) | _pendiente_ | — (Swagger solo en staging) |
| recommender | _pendiente_ | _pendiente_ |
| notifications | _pendiente_ | _pendiente_ |

## 9. Checklist de release a producción

> La lista completa para marcar en cada release está en [13-checklist-despliegue.md](13-checklist-despliegue.md).

1. Todo lo del sprint en *Hecho* y probado en staging por el QA del sprint.
2. PR `develop → main` (`release: sprint N`) en cada repo con cambios, aprobado por un maintainer.
3. Migraciones revisadas (no borran datos).
4. Merge → GitHub Actions publica en producción → prueba de humo del flujo completo.
5. `gh release create v0.N.0 --generate-notes` en cada repo.
6. Si algo falla: volver a ejecutar el workflow de la versión anterior (*Actions → deploy → Re-run* sobre el commit previo) y abrir `hotfix/*`.

## 10. Problemas comunes

| Síntoma | Causa probable |
|---------|----------------|
| Staging tarda ~1 minuto en responder | El plan F1 se duerme. Es normal; abre los servicios antes de una demo |
| Staging deja de responder hasta el día siguiente | Se agotaron los 60 min de CPU diarios del F1. Revisar que nada esté en bucle |
| `deploy.yml` falla con 401 | El *publish profile* venció o se desactivó la autenticación básica de publicación; correr de nuevo la parte del script que lo guarda |
| Error de conexión a PostgreSQL | Falta `Ssl Mode=Require` o la regla de firewall |
| Java no responde en Azure | Falta `SERVER_PORT=80` |
