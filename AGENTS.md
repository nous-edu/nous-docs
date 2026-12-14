# AGENTS.md · nous-docs

Instrucciones para asistentes de IA (Claude Code, GitHub Copilot, Cursor, Codex) que trabajen en este repo.
Las personas también deberían leerlo: resume las reglas que más se rompen.

**Proyecto:** Nous, plataforma de orientación vocacional (estudiante busca carrera → ve universidades y programas).
**Este repo:** Markdown · Mermaid.

## Reglas para todo el proyecto

1. **Lee antes de cambiar código:** [03-arquitectura-hexagonal.md](https://github.com/nous-edu/nous-docs/blob/develop/03-arquitectura-hexagonal.md), [04-equipo-y-responsabilidades.md](https://github.com/nous-edu/nous-docs/blob/develop/04-equipo-y-responsabilidades.md) y [07-convenciones-de-codigo.md](https://github.com/nous-edu/nous-docs/blob/develop/07-convenciones-de-codigo.md).
2. **Solo toca las carpetas del issue en el que trabajas.** Cada carpeta tiene un dueño (ver `.github/CODEOWNERS`). Si hace falta cambiar algo de otro, dilo en vez de hacerlo.
3. **Contratos de API:** respeta los ejemplos de [api/contratos](https://github.com/nous-edu/nous-docs/blob/develop/api/contratos/README.md) (nombres en `camelCase`, fechas ISO UTC, dinero como entero en COP, errores `ProblemDetails`, JWT HS256 con claim `role`). No cambies un contrato sin que el humano lo confirme.
4. **Nunca escribas secretos** (contraseñas, `JWT_SECRET`, API keys, cadenas de conexión reales) en código, pruebas, commits ni documentación. Usa variables de entorno y actualiza `.env.example` con valores falsos.
5. **No edites migraciones ya mergeadas.** Para cambiar la base de datos crea una migración nueva.
6. **Pruebas:** todo caso de uso nuevo lleva su prueba. Antes de terminar, corre los mismos comandos que el CI (abajo) y asegúrate de que pasan.
7. **Git:** rama `feature/<n>-descripcion` desde `develop`; commits con Conventional Commits en español (`feat(catalogo): filtrar programas por ciudad`); PR a `develop` con `Closes #<n>`. No hagas push a `main` ni a `develop`, ni merge de PRs.
8. **No agregues dependencias** sin que el humano lo pida (una dependencia nueva por PR).
9. **No inventes:** si un endpoint, campo o regla no está en la documentación o en el issue, pregunta.
10. Escribe en **español** los mensajes de commit, comentarios y textos de la interfaz.

## Qué hay en este repo

Es la **fuente de verdad** del proyecto: si algo no está aquí, no está acordado.

```
00..13-*.md        documentación numerada (ver README.md)
adr/               decisiones de arquitectura (copiar adr/000-plantilla.md)
api/contratos/     ejemplos JSON de cada endpoint
guias/             guías paso a paso por persona
```

- Cambiar una regla, un contrato o una decisión requiere un **ADR** o, como mínimo, que el humano lo confirme.
- Mantén el estilo: frases cortas, tablas para comparar, sin emojis, en español.
- Los enlaces entre documentos son relativos (`[texto](05-flujo-de-trabajo.md)`).
- No pegues código largo en los documentos: enlaza el archivo del repo correspondiente.
