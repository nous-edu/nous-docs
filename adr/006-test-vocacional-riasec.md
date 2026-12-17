# ADR-006: Test vocacional RIASEC: preguntas, puntaje y mapeo a carreras

- **Estado**: Propuesto
- **Fecha**: 2026-12-17
- **Autores**: @IsaacRG5
- **Revisores**: @KevinGo24 (.NET, catálogo), @rodriguezvjhona-droid (Node, interfaz del test)

## Contexto
`nous-recommender` debe recomendar carreras a estudiantes a partir de un test vocacional. Usamos el modelo
RIASEC de Holland, que describe seis tipos de interés: Realista, Investigador, Artístico, Social,
Emprendedor y Convencional.

Antes de programar hay que fijar tres cosas: qué preguntas se hacen y con qué escala, cómo se calcula el
perfil del estudiante, y cómo se relaciona ese perfil con el campo `CAREER.riasecCodes` de `nous-api-core`.
Las decisiones afectan a tres equipos: Java calcula y guarda el perfil, .NET define el código de cada carrera
y Node muestra las preguntas y el resultado.

Restricciones:
- MVP de pocas semanas y sin psicólogos en el equipo: el test es una **orientación**, no una prueba psicológica validada.
- El cálculo debe ser determinista y probarse con pruebas unitarias, sin base de datos.
- El servidor siempre calcula el puntaje: el cliente solo envía qué opción eligió en cada pregunta.

## Opciones consideradas

**Formato de respuesta**
1. **Sí / no** — rápido de responder, pero da solo dos niveles y produce muchos empates entre áreas.
2. **Escala de 1 a 5** (de "No me gusta nada" a "Me gusta mucho") — capta matices, es fácil de entender y de mostrar en pantalla.
3. **Elegir entre dos actividades** — evita que alguien conteste todo "me gusta", pero obliga a muchas más preguntas y cuesta más escribirlas bien.

**Cantidad de preguntas**
1. **30** (5 por área) — corto, pero con poca precisión por área.
2. **36** (6 por área) — dentro del rango pedido, unos 5 a 8 minutos, con las mismas preguntas en todas las áreas.
3. **42** (7 por área) — más preciso, pero más largo y con más riesgo de que el estudiante abandone.

**Cálculo del puntaje**
1. **Suma simple** de los puntos de las preguntas de cada área — fácil de explicar, de probar y de reproducir a mano.
2. **Suma ponderada** (preguntas con distinto peso) — podría afinar el resultado, pero sin datos que lo justifiquen añade complejidad sin beneficio claro.

## Decisión

### Formato
- **36 preguntas, 6 por área RIASEC**, todas obligatorias y con una sola respuesta cada una.
- **Escala de 1 a 5**, que equivale a **0 a 4 puntos** (1 = 0 puntos, 5 = 4 puntos), para que "No me gusta nada" no sume.
- Enunciado común: "¿Qué tanto te gusta...?". Cada pregunta mide **una sola área**.
- Cada pregunta tiene un identificador estable (`R1`, `I3`, `S6`...) que no cambia aunque se ajuste el texto.
- Las preguntas son de redacción propia. El test es una **orientación vocacional**, no una prueba psicológica validada.

### Puntaje
- **Puntaje de un área** = suma de los puntos de sus 6 preguntas: de 0 a 24.
- **Suma simple**, sin pesos.
- El cálculo se hace **siempre en el servidor** (`nous-recommender`). El cliente solo envía qué opción eligió en cada pregunta, nunca puntajes.

### Áreas principales
1. Ordenar las seis áreas por puntaje, de mayor a menor.
2. **Desempate** con el orden fijo R, I, A, S, E, C, para que las mismas respuestas den siempre el mismo resultado.
3. Tomar las **2 primeras**. Incluir una **tercera** solo si su puntaje está a **2 puntos o menos** del de la segunda. Nunca más de 3.
4. Si las seis áreas tienen exactamente el mismo puntaje (por ejemplo, todo respondido igual), `topAreas` y `recommendedCareers` quedan vacíos y la interfaz invita a repetir el test.

**Ejemplo**

| R | I | A | S | E | C | topAreas | Por qué |
|---|---|---|---|---|---|----------|---------|
| 10 | 22 | 8 | 12 | 7 | 18 | I, C | S (12) está a 6 puntos de C (18) |
| 10 | 22 | 8 | 17 | 7 | 18 | I, C, S | S (17) está a 1 punto de C (18) |
| 15 | 15 | 15 | 15 | 15 | 15 | (vacío) | las seis áreas empatan |

### Validación del envío
`POST /api/test/attempts` se rechaza (400) si faltan respuestas, si hay preguntas repetidas, si alguna opción no pertenece a su pregunta o si el identificador no existe. El estudiante se toma del token JWT (`sub`), nunca del cuerpo de la petición.

### Banco de preguntas
*(se agrega en el siguiente paso)*

### Mapeo a carreras
*(pendiente de acordar con CS-2)*

## Consecuencias
*(se completa al final)*
