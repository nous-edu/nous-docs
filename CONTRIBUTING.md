# Cómo contribuir

Resumen rápido. La guía completa está en
[rumbo-docs/05-flujo-de-trabajo.md](https://github.com/rumbo-edu/rumbo-docs/blob/develop/05-flujo-de-trabajo.md).

1. Toma un issue del tablero (columna **Por hacer**), asígnatelo y muévelo a **En progreso**.
2. Crea tu rama desde `develop`:
   ```bash
   git switch develop && git pull
   git switch -c feature/<numero-issue>-descripcion-corta   # ej: feature/12-login-jwt
   ```
3. Haz commits pequeños con [Conventional Commits](https://www.conventionalcommits.org/es/):
   `feat: agrega filtro por ciudad`, `fix: corrige paginación`, `docs: ...`
4. Sube la rama y abre un Pull Request hacia `develop` usando la plantilla. Escribe `Closes #<numero>`.
5. Pide revisión (mínimo 1 aprobación). Resuelve los comentarios.
6. Se mergea con **Squash and merge**. La rama se borra sola y el issue pasa a **Hecho**.

Nunca hagas push directo a `main` ni a `develop`. Nunca subas archivos `.env`.
