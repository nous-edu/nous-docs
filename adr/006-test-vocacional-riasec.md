# ADR-006: Test vocacional RIASEC: preguntas, puntaje y mapeo a carreras

- **Estado**: Propuesto
- **Fecha**: 2026-12-17
- **Autores**: @IsaacRG5
- **Revisores**: @KevinGo24 (.NET, catálogo), @rodriguezvjhona-droid (frontend Next.js, interfaz del test)

## Contexto
`nous-recommender` debe recomendar carreras a estudiantes a partir de un test vocacional. Usamos el modelo
RIASEC de Holland, que describe seis tipos de interés: Realista, Investigador, Artístico, Social,
Emprendedor y Convencional.

Antes de programar hay que fijar tres cosas: qué preguntas se hacen y con qué escala, cómo se calcula el
perfil del estudiante, y cómo se relaciona ese perfil con el campo `Career.RiasecCodes` de `nous-api-core`.
Las decisiones afectan a tres equipos: Java calcula y guarda el perfil, .NET define el código de cada carrera
y el frontend (Next.js) muestra las preguntas y el resultado.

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

**Mapeo del perfil a carreras**
1. **Coincidencia exacta del par** (el código de la carrera debe ser igual a las dos primeras áreas del estudiante) — muy fácil de explicar, pero deja muchos estudiantes sin ninguna recomendación.
2. **Superposición de letras** (cuántas letras del código están entre las áreas principales) — sencilla, pero ignora el orden y produce muchos empates.
3. **Afinidad ponderada con los puntajes reales** (la letra dominante pesa el doble) — usa todo el perfil, ordena los resultados y se prueba fácilmente; es algo más difícil de explicar que las anteriores.

## Decisión

Se adopta un test de **36 preguntas** (6 por área RIASEC) con **escala de 1 a 5**, puntaje por **suma simple**
de cada área y recomendación de carreras por **afinidad ponderada** entre ese perfil y el código RIASEC de cada
carrera. El detalle está en las secciones siguientes.

### Formato
- **36 preguntas, 6 por área RIASEC**, todas obligatorias y con una sola respuesta cada una.
- **Escala de 1 a 5**: cada pregunta tiene **5 opciones** con `value` de **0 a 4** (1 = 0 puntos, 5 = 4 puntos),
  para que "No me gusta nada" no sume. Textos de las opciones: *No me gusta nada · Me gusta poco · Me es indiferente ·
  Me gusta · Me gusta mucho*.
- Enunciado común: "¿Qué tanto te gusta...?". Cada pregunta mide **una sola área**.
- Cada pregunta tiene un **`code` estable** (`R1`, `I3`, `S6`...). Es el identificador que usa el historial y no cambia
  aunque se ajuste el texto. El `id` numérico es interno de la base de datos.
- Las preguntas son de redacción propia. El test es una **orientación vocacional**, no una prueba psicológica validada.
- El contrato `api/contratos/recommender-test-questions.json` se actualiza en el mismo PR de este ADR (5 opciones con
  `value` de 0 a 4, `id` numérico y campo `code`).

### Puntaje
- **Puntaje de un área** = suma de los puntos de sus 6 preguntas: de 0 a 24.
- **Suma simple**, sin pesos.
- El cálculo se hace **siempre en el servidor** (`nous-recommender`). El cliente solo envía qué opción eligió en cada
  pregunta, nunca puntajes.

### Áreas principales
1. Ordenar las seis áreas por puntaje, de mayor a menor.
2. **Desempate** con el orden fijo R, I, A, S, E, C, para que las mismas respuestas den siempre el mismo resultado.
3. Tomar las **2 primeras**. Incluir una **tercera** solo si su puntaje está a **2 puntos o menos** del de la segunda.
   Nunca más de 3.
4. Si las seis áreas tienen exactamente el mismo puntaje (por ejemplo, todo respondido igual), `topAreas` y
   `recommendedCareers` quedan vacíos y la interfaz invita a repetir el test.

**Ejemplo**

| R | I | A | S | E | C | topAreas | Por qué |
|---|---|---|---|---|---|----------|---------|
| 10 | 22 | 8 | 12 | 7 | 18 | I, C | S (12) está a 6 puntos de C (18) |
| 10 | 22 | 8 | 17 | 7 | 18 | I, C, S | S (17) está a 1 punto de C (18) |
| 15 | 15 | 15 | 15 | 15 | 15 | (vacío) | las seis áreas empatan |

### Validación del envío
`POST /api/test/attempts` se rechaza (400) si faltan respuestas, si hay preguntas repetidas, si alguna opción no
pertenece a su pregunta o si el identificador no existe. El estudiante se toma del token JWT (`sub`), nunca del
cuerpo de la petición. El formato exacto del error se define en la HU #6.

### Banco de preguntas

Escala de respuesta (la misma para todas): 1 No me gusta nada · 2 Me gusta poco · 3 Me es indiferente ·
4 Me gusta · 5 Me gusta mucho. Enunciado común: **"¿Qué tanto te gusta...?"**

| Code | Área | Pregunta |
|------|------|----------|
| R1 | Realista | Armar o reparar objetos, aparatos o muebles con tus propias manos |
| R2 | Realista | Trabajar con herramientas o maquinaria, como taladros, soldadura o motores |
| R3 | Realista | Cultivar plantas o cuidar animales en el campo |
| R4 | Realista | Trabajar al aire libre en lugar de en una oficina |
| R5 | Realista | Instalar o arreglar conexiones eléctricas, tuberías o equipos de una casa |
| R6 | Realista | Mantener o reparar vehículos, como motos, carros o bicicletas |
| I1 | Investigador | Hacer experimentos para descubrir cómo funciona algo |
| I2 | Investigador | Resolver problemas de matemáticas o de lógica difíciles |
| I3 | Investigador | Investigar a fondo las causas de un fenómeno natural o de una enfermedad |
| I4 | Investigador | Leer sobre descubrimientos científicos o avances tecnológicos |
| I5 | Investigador | Analizar datos o estadísticas para encontrar patrones |
| I6 | Investigador | Estudiar cómo funcionan el cuerpo humano, los ecosistemas o el universo |
| A1 | Artístico | Dibujar, pintar o diseñar imágenes y objetos |
| A2 | Artístico | Escribir cuentos, poemas, canciones o guiones |
| A3 | Artístico | Tocar un instrumento, cantar o componer música |
| A4 | Artístico | Actuar, bailar o presentarte frente a un público |
| A5 | Artístico | Tomar fotos o grabar y editar videos |
| A6 | Artístico | Crear ideas o diseños propios, sin seguir un modelo ya establecido |
| S1 | Social | Ayudar a otras personas a resolver sus problemas personales |
| S2 | Social | Enseñar o explicar algo a otros hasta que lo entiendan |
| S3 | Social | Cuidar a personas enfermas, mayores o que necesitan apoyo |
| S4 | Social | Participar en proyectos de voluntariado o ayuda a la comunidad |
| S5 | Social | Escuchar y acompañar a alguien que está pasando por un mal momento |
| S6 | Social | Participar en actividades en grupo donde todos se apoyan entre sí |
| E1 | Emprendedor | Convencer a otras personas de que apoyen una idea o un proyecto tuyo |
| E2 | Emprendedor | Crear tu propio negocio o emprendimiento |
| E3 | Emprendedor | Liderar un grupo y tomar decisiones por todos |
| E4 | Emprendedor | Vender productos o servicios y negociar un buen precio |
| E5 | Emprendedor | Organizar eventos o proyectos y lograr que otros participen |
| E6 | Emprendedor | Asumir riesgos para alcanzar una meta ambiciosa |
| C1 | Convencional | Organizar documentos, archivos o información de forma ordenada |
| C2 | Convencional | Llevar cuentas, presupuestos o registros de dinero |
| C3 | Convencional | Seguir procedimientos y reglas paso a paso con exactitud |
| C4 | Convencional | Trabajar con hojas de cálculo, tablas o bases de datos |
| C5 | Convencional | Revisar datos o textos para encontrar y corregir errores |
| C6 | Convencional | Planear tu tiempo y tus tareas con una agenda o una lista detallada |

**Orden de presentación.** Las preguntas se muestran **intercaladas**, no agrupadas por área:
R1, I1, A1, S1, E1, C1, R2, I2, A2, S2, E2, C2, ..., C6. Si se mostraran por bloques, el estudiante
notaría el patrón y tendería a contestar parecido en todo un bloque. El orden es el mismo para todos
los estudiantes y se guarda en la columna de posición del banco de preguntas (HU #5).

### Mapeo a carreras

**Campo `Career.RiasecCodes` (nous-api-core)**
- Es **un solo código de 1 a 3 letras**, obligatorio. Ejemplos: `IR`, `SA`, `IRC`.
- Las letras son de `R I A S E C`. El **orden importa**: la primera letra es el interés dominante y la segunda
  el secundario. Si el código trae una tercera letra, no entra en el cálculo.
- Se lee sin distinguir mayúsculas de minúsculas ni espacios. Un código vacío o con letras fuera de RIASEC
  se **ignora** (esa carrera no se recomienda), sin hacer fallar la petición.

**Cálculo**
1. Con el código `XY`: **afinidad bruta** = `2 × puntaje(X) + puntaje(Y)`. Va de 0 a 72. Si el código
   tiene una sola letra `X`, se usa `Y = X` (afinidad bruta = `3 × puntaje(X)`), para que sea comparable con los
   de dos letras.
2. **Afinidad** = `afinidad bruta / 72`, redondeada a 2 decimales (la mitad sube). Va de 0.00 a 1.00,
   como en el contrato `recommender-test-attempt.json`. La interfaz la muestra como porcentaje.
3. **Candidatas**: solo carreras cuya **primera letra** esté en `topAreas`.
4. **Orden**: por afinidad bruta de mayor a menor; en empate, por nombre de la carrera (alfabético).
5. Se devuelven como máximo **10 carreras**, cada una con su afinidad.
6. Si `topAreas` está vacío, no se recomienda ninguna.

**Ejemplo**: puntajes R=10, I=22, A=8, S=12, E=7, C=18, es decir `topAreas = I, C`
(carreras y códigos de ejemplo, no son datos reales):

| Carrera | `riasecCodes` | Cálculo | Afinidad | ¿Candidata? |
|---------|---------------|---------|----------|-------------|
| Ingeniería de Sistemas | `IC` | 2×22 + 18 = 62 → 62/72 | **0.86** | Sí (I) |
| Medicina | `IS` | 2×22 + 12 = 56 → 56/72 | **0.78** | Sí (I) |
| Contaduría Pública | `CE` | 2×18 + 7 = 43 → 43/72 | **0.60** | Sí (C) |
| Psicología | `SI` | la dominante es S | — | No (S no está en `topAreas`) |

**Cómo obtiene `nous-recommender` las carreras**
- A través del puerto `CareerCatalogPort`, que llama a `GET /api/careers` de `nous-api-core`.
- La respuesta debe incluir `riasecCodes` en cada carrera.
- *Pendiente de acordar con CS-2:* un filtro `?riasec=` (o un tamaño de página mayor). Mientras no exista,
  el adaptador pide las carreras paginadas y filtra en Java.

## Consecuencias

**Qué se vuelve más fácil**
- El perfil y la recomendación son reglas simples y deterministas: se prueban con pruebas unitarias, sin base de datos, y las mismas respuestas siempre dan el mismo resultado.
- Las preguntas tienen un `code` estable, así que se puede mejorar su redacción sin romper el historial.

**Qué se vuelve más difícil**
- El resultado es una **orientación**, no un diagnóstico: la interfaz debe decirlo con claridad.
- Si cambian las preguntas o la regla de puntaje, los intentos antiguos dejan de ser comparables con los nuevos. Por eso cada intento guarda sus puntajes por área, no solo el resultado final.
- La calidad de las recomendaciones depende de que cada carrera tenga bien asignado su `riasecCodes`.
- El desempate fijo (R, I, A, S, E, C) favorece levemente a las primeras letras, pero solo ocurre cuando hay empates exactos.

**Puntos a confirmar en la revisión (CS-2)**
- Código de una sola letra: se usa `Y = X` (afinidad `3 × X`).
- Código de tres letras: la tercera letra no se usa en el cálculo.
- Filtro `?riasec=` en `GET /api/careers`, o un tamaño de página mayor.

**Qué hay que hacer ahora**
- `nous-recommender` #5: tablas del esquema `recommender` y carga de las 36 preguntas.
- `nous-recommender` #6: implementar puntaje, áreas principales y afinidad, con pruebas.
- CS-2: `Career.RiasecCodes` ya existe (un código de 1 a 3 letras, obligatorio); falta exponerlo en `GET /api/careers`.
- Frontend: mostrar las preguntas intercaladas, con la escala de 1 a 5 y un aviso de que es una orientación.
- `nous-docs`: actualizar `api/contratos/recommender-test-questions.json` en este mismo PR.
