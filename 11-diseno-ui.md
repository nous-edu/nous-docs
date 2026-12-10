# 11 · Diseño de interfaz

Referencia visual tomada de los primeros mockups del equipo. El diseño final vive en Figma
(_pegar enlace_); este documento fija **qué pantallas hay, qué muestra cada una y qué datos necesita**,
para que frontend y backend trabajen sobre lo mismo.

## Estilo visual

Hay dos variantes en los mockups. El equipo elige una en el Sprint 0 y se anota aquí.

| | Variante A | Variante B |
|---|---|---|
| Color principal | Morado / índigo | Verde oscuro |
| Fondo | Blanco con cabecera lavanda suave | Blanco |
| Botón principal | Relleno morado | Relleno verde |
| Sensación | Moderna, tecnológica | Institucional, sobria |

**Decisión:** _pendiente_

Comunes a ambas:
- Tipografía sans-serif (Inter o similar), tarjetas blancas con borde suave y esquinas redondeadas.
- Etiquetas (chips) grises para atributos: *Acreditación Alta Calidad*, *Pública*, *Investigación*.
- Estado con colores: verde = Activo/Contactado, gris = Borrador, amarillo = Pendiente.
- Íconos de línea (Lucide o Heroicons), nunca emojis.
- Diseño responsive: en móvil los filtros pasan a un panel desplegable y las tarjetas a una columna.

## Pantallas

### 1. Búsqueda de carreras (estudiante)
- **Barra superior**: logo, *Buscar carreras*, *Universidades*, *Para universidades*, notificaciones y avatar.
- **Buscador** grande centrado: "Ingeniería de Sistemas". Opcional: selector de ciudad al lado.
- **Filtros** en fila (chips desplegables): Ciudad · Modalidad · Precio por semestre · Duración ·
  Tipo (pública/privada) · *Más filtros* (nivel, jornada, acreditación).
- **Contador**: "34 universidades encontradas para *Ingeniería de Sistemas*".
- **Tarjeta de resultado** (una por programa):
  - Logo y nombre de la universidad, título del programa.
  - Semestres · modalidad · ciudad · costo por semestre (o "Pública, según PBM").
  - Chips de atributos.
  - Botones: **Solicitar información** (principal), **Guardar / Comparar**, **Ver pensum**.
- **Barra flotante de comparación** abajo: "Comparar carreras: 2 seleccionadas" → *Comparar ahora*.
- **Lateral** (escritorio): *Universidad destacada* con foto, carreras disponibles y próximo evento.

Datos: `GET /api/programs` con filtros, paginación y datos de la universidad embebidos.

### 2. Perfil público de universidad
- Migas de pan, logo, nombre, insignia **Verificada**, ciudad.
- **Foto de portada** grande del campus.
- **Pestañas**: Información general · Carreras ofertadas (N) · Admisiones y costos · Instalaciones ·
  *Publicaciones* (ver propuestas).
- Columna central: carreras destacadas (semestres, costo, *Ver detalles*).
- Tarjeta lateral fija **"¿Te interesa estudiar aquí?"** con *Solicitar información de admisión*
  y *Agendar visita al campus / charla virtual* (ver propuestas).

Datos: `GET /api/universities/{id}` con sus programas publicados. Requiere el campo nuevo `coverImageUrl`.

### 3. Detalle de programa
Igual que la tarjeta de resultado, ampliada: descripción, requisitos de admisión, perfil de egreso,
campo laboral, jornada, código SNIES, **pensum** (enlace o PDF) y botón de solicitar información.

### 4. Panel de universidad
- **Menú lateral**: Resumen · Programas · Solicitudes (con contador de nuevas) · Estadísticas · Configuración.
- **Indicadores** arriba: Total de solicitudes · Visitas al perfil · Programas activos.
- **Gestión de programas**: lista con estado *Activo* / *Borrador* y botón *Publicar nuevo programa*.
- **Últimos estudiantes interesados**: nombre, programa de interés, estado (*Pendiente* / *Contactado*),
  acciones *Ver perfil* y *Enviar mensaje* (en el MVP, *Enviar mensaje* abre el correo del estudiante).

Datos: `GET /api/me/university`, `/programs`, `/info-requests`. "Visitas al perfil" requiere contar
visitas (ver propuestas); mientras tanto ese indicador no se muestra.

### 5. Test vocacional, favoritos/comparador, login/registro, panel admin
Sin mockup todavía. Se diseñan en Figma siguiendo el mismo estilo (issue de wireframes, Sprint 0).

## Qué entra al MVP y qué es propuesta

Los mockups incluyen cosas que no estaban en el alcance original
([01-vision-y-alcance.md](01-vision-y-alcance.md)). Así quedan mientras el equipo decide:

| Elemento del mockup | Estado |
|---------------------|--------|
| Filtros, tarjetas, comparación, solicitar información, panel con solicitudes | **MVP** (ya planeado) |
| Programa en *Borrador* / *Activo* | **MVP** (es el campo `isPublished`) |
| Insignia *Verificada* | **MVP** (universidad con estado `Approved`) |
| Foto de portada de la universidad | **MVP**, cambio pequeño (`coverImageUrl`) |
| *Ver pensum* | **MVP**, cambio pequeño (`curriculumUrl` en programa) |
| Calificaciones y reseñas (estrellas) | Propuesta, fase 2 |
| Publicaciones / comunidad de universidades | Propuesta |
| Agendar visita al campus o charla virtual | Propuesta |
| Seguir universidad | Propuesta |
| Universidad destacada | Propuesta |
| Estadísticas (visitas al perfil) | Propuesta |

Las propuestas se votan en la planeación siguiendo [10-como-proponer-cambios.md](10-como-proponer-cambios.md).
