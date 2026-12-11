# ADR-004: Despliegue en Azure con PostgreSQL administrado

- **Estado**: Aceptado (reemplaza a [ADR-003](003-despliegue-render-neon.md))
- **Fecha**: 2026-12-10

## Contexto
El equipo quiere usar **Azure**: es la nube más pedida en ofertas .NET, hay crédito gratuito con
Azure for Students y queremos experiencia real con servicios administrados para el portafolio.

## Opciones consideradas
1. **App Service (código)** — se sube el código compilado; Azure pone el runtime (.NET, Java, Node). Sin registro de contenedores. Plan F1 gratis para staging.
2. **Container Apps + Azure Container Registry** — más flexible y moderno, pero el registro cuesta y la configuración es mayor.
3. **Máquina virtual** — control total, pero hay que administrar el sistema operativo.

## Decisión
- **App Service Linux** para los 4 servicios: plan **F1** (staging) y **B1** (producción).
- **Azure Database for PostgreSQL – Flexible Server** (B1ms) con dos bases (`nous_stg`, `nous_prod`) y un esquema por servicio.
- **Azure Blob Storage** para imágenes (reemplaza a Cloudinary).
- **Application Insights** para logs.
- Despliegue desde **GitHub Actions** con *publish profile* (no requiere permisos de administrador del directorio de Azure).
- Infraestructura creada con un script de Azure CLI versionado (`nous-infra/azure/provision.sh`).

## Consecuencias
- Un solo integrante (el líder del proyecto, LP) administra la suscripción; el resto despliega solo con merges.
- Hay que vigilar el crédito: alerta de presupuesto en Cost Management.
- El plan F1 se duerme y tiene 60 min de CPU al día: suficiente para staging, no para producción.
- Gracias a la arquitectura hexagonal ([ADR-005](005-arquitectura-hexagonal.md)), cambiar de proveedor
  (por ejemplo Blob → otro almacenamiento) solo afecta un adaptador.
