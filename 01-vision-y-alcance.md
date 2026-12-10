# 01 · Visión y alcance

## El problema

Un estudiante que sale de grado 11 sabe más o menos qué le gusta, pero no sabe **dónde** estudiarlo,
**cuánto** cuesta, **cuánto** dura ni qué universidades lo ofrecen en su ciudad. La información
está repartida en decenas de sitios web distintos.

Las universidades, por su parte, no tienen un canal simple para llegar a esos estudiantes.

## La solución

Una plataforma web con tres tipos de usuario:

| Rol | Qué hace |
|-----|----------|
| **Estudiante** | Busca carreras, compara programas de distintas universidades, guarda favoritos, hace un test vocacional y solicita información a una universidad. |
| **Universidad** | Se registra, es verificada por un admin y mantiene su perfil y sus programas académicos. Recibe las solicitudes de información de los estudiantes. |
| **Administrador** | Aprueba o rechaza universidades y administra el catálogo general de carreras. |

### Conceptos clave (importante para todo el equipo)

- **Carrera**: concepto general del catálogo. Ej: *Ingeniería de Sistemas*. La administra el admin.
- **Programa**: una carrera ofrecida por una universidad concreta, con sus datos propios.
  Ej: *Ingeniería de Sistemas en la Universidad X, sede Medellín, presencial, 10 semestres, $X por semestre*.
  Lo administra cada universidad.
- Una carrera tiene muchos programas; cada programa pertenece a una universidad.

## Alcance del MVP

### Entra ✅

**Estudiante**
- Registro e inicio de sesión (también se puede buscar sin cuenta).
- Buscar carreras por nombre y área de conocimiento.
- Ver los programas de una carrera con filtros: ciudad, modalidad, universidad pública/privada, costo, nivel.
- Ver detalle de un programa y de una universidad.
- Guardar programas en favoritos y comparar hasta 3.
- Test vocacional con resultado por áreas y carreras recomendadas.
- Solicitar información a una universidad sobre un programa.

**Universidad**
- Registro (queda *pendiente* hasta que un admin la apruebe).
- Editar su perfil: descripción, logo, ciudad, sedes, web, acreditación, contacto.
- Crear, editar, publicar/ocultar y eliminar sus programas.
- Ver las solicitudes de información recibidas.

**Administrador**
- Aprobar o rechazar universidades.
- Administrar el catálogo de carreras.

### No entra (por ahora) ❌

Pagos, chat en tiempo real, app móvil nativa, inscripción/matrícula real, becas,
reseñas de estudiantes, integración con el SNIES. Cualquiera de estas puede proponerse
como fase 2 siguiendo [10-como-proponer-cambios.md](10-como-proponer-cambios.md).

## Historias de usuario principales

1. Como **estudiante** quiero escribir el nombre de una carrera y ver qué universidades la ofrecen, para conocer mis opciones.
2. Como **estudiante** quiero filtrar por ciudad y costo, para descartar opciones que no puedo tomar.
3. Como **estudiante** quiero comparar programas lado a lado, para decidir mejor.
4. Como **estudiante indeciso** quiero hacer un test, para descubrir qué carreras van con mi perfil.
5. Como **estudiante** quiero pedir información a una universidad sin buscar su correo.
6. Como **universidad** quiero publicar mis programas con sus datos, para que los estudiantes me encuentren.
7. Como **universidad** quiero ver quién pidió información, para contactarlo.
8. Como **admin** quiero verificar las universidades, para que no se publique información falsa.

## Criterios de éxito del proyecto

- Los 4 servicios desplegados y funcionando en producción.
- Un flujo completo demostrable: universidad se registra → admin aprueba → universidad publica
  programa → estudiante lo encuentra, lo compara y solicita información → universidad recibe la solicitud.
- Cada integrante tiene PRs mergeados en su servicio (contribución visible para su portafolio).
