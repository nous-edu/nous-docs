# Guías paso a paso

Cada guía lleva a una persona de **cero a PR listo** en una tarea concreta: qué archivos son suyos,
los comandos exactos para crear la rama, el código de cada paso y cómo comprobar que funciona.
El código de estas guías **se probó** antes de publicarlas (compila, pasa el CI y arranca).

Se escriben primero para las tareas que **bloquean a otros** (ver *Cuellos de botella* en el
`REPORTE-EQUIPO.md` del repo nous-setup). Las demás tareas tienen el detalle en su issue.

| Guía | Para | Issue | Desbloquea a |
|---|---|---|---|
| [GUIA-00-conectarse-a-github.md](GUIA-00-conectarse-a-github.md) | **Todos** (primer día y cada PC nuevo) | — | Poder clonar, hacer push y usar la IA sin error 403 |
| [GUIA-CS1-base-api-core.md](GUIA-CS1-base-api-core.md) | @ChrisOnfroy (CS-1) | [nous-api-core#3](https://github.com/nous-edu/nous-api-core/issues/3) | CS-2, CS-3 y todo el backend C# |
| [GUIA-ND1-base-web.md](GUIA-ND1-base-web.md) | @rodriguezvjhona-droid (ND-1) | [nous-web#3](https://github.com/nous-edu/nous-web/issues/3) | Todas las pantallas (ND-1 y LP) |
| [GUIA-JV1-base-recommender.md](GUIA-JV1-base-recommender.md) | @IsaacRG5 (JV-1) | [nous-recommender#3](https://github.com/nous-edu/nous-recommender/issues/3) | El test vocacional en la web |

## Cómo escribir una guía nueva

Copia la estructura de una existente:

1. Encabezado: issue, responsable, revisor, rama, qué leer antes y requisitos.
2. **Qué cubre:** tabla de criterios del issue y en qué paso se cumple cada uno.
3. **Tus archivos:** lista de carpetas que toca (y que nadie más toca).
4. **Orden:** qué no depende de nadie y qué espera el PR de otro.
5. Pasos numerados con comandos y código completo.
6. **Probar y subir:** los mismos comandos que corre el CI, y cómo abrir el PR.
7. **Después de esta guía:** las siguientes tareas.

No pegues archivos enormes: si el código ya está en el repo, enlázalo con su ruta.
