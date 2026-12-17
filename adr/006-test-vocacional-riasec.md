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
