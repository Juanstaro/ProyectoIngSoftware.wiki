# Requisitos Funcionales
### Página de Creación de Cuenta

- El usuario debe ingresar un nombre y una clave numérica de 4 dígitos.
- Al hacer clic en el botón "Crear", la información se almacena en la base de datos.
- La información es exclusiva para cada usuario.
- El acceso futuro se realiza con el mismo nombre y clave.
- Si la clave es incorrecta, el usuario no puede acceder hasta ingresar la clave correcta.
- Tras la creación exitosa, el usuario es redirigido a la Página 2.

### Página 2: Menú Principal

- Esta página presenta tres botones: "Entrenar", "Partidos", y "Asistencias".
- Al seleccionar cualquiera de los botones, el usuario es redirigido a la página correspondiente.

### Página de Partidos

- El título es "Categorías".
- Se presentan cuatro botones: "Niños", "Adolescentes", "Adultos", y "Salir".
- El botón "Salir" redirige a la Página 2.
- Los botones de categorías llevan a la Página de Categoría correspondiente.

### Página de Categoría

El usuario debe ingresar:
Nombre del equipo.
Información de 5 jugadores (posición, fecha de nacimiento, número de identificación).
Información del entrenador (nombre, experiencia).
La información se guarda en la base de datos y es accesible solo para el usuario que la ingresó.
Hay dos botones:
"Inscripción por partido: $30,000", que redirige a la Página de Pago.
"Cancelar", que regresa a la Página 2.
Página de Pago

El usuario debe ingresar:
Nombre completo.
Número de identificación.
Número de celular.
Los botones disponibles son:
"Pagar", que redirige a la Página de Facturación.
"Cancelar", que regresa a la Página 2.
Página de Facturación

Se genera un archivo de factura con los datos del cliente, fecha, hora, y número de posición asignado para el partido.
La factura incluye el nombre de la empresa "D Y J S.A.S." y un mensaje sobre la pérdida por W si el equipo no asiste completo.
Al finalizar, el equipo registrado se muestra automáticamente en la Página de Asistencias.
Página de Asistencias

Título: "Asistencias".
Se muestra una tabla con la información de los equipos que han pagado, organizados por posición en la factura.
Cada fila (partido) es un botón que redirige a la Página de Asistencia Partido.
Hay un botón "Partidos Jugados" que lleva a una tabla con el historial de partidos jugados.
Página de Asistencia Partido

Muestra los dos equipos programados para jugar según la posición en la factura.
Frente al nombre de cada equipo, hay una casilla que indica "SI ASISTIÓ" al hacer clic y "NO ASISTIÓ" al hacer doble clic.
El botón "Registrar" guarda la información en un archivo de texto y actualiza la Página de Asistencias en la sección de "Partidos Jugados".
Página de Entrenamiento

Título: "Entrenamiento".
Botones disponibles:
"Niños", "Adolescentes", "Adultos".
"Registro de Entrenamiento".
"Salir", que regresa a la Página 2.
Al seleccionar una categoría, se genera un archivo de texto con el nombre del usuario, mensaje de asistencia, fecha, hora y ubicación.
La información se guarda en la sección Registro de Entrenamiento, y se muestra en una tabla organizada por fechas.
Requisitos No Funcionales
Seguridad

La información del usuario debe ser segura y confidencial.
Las claves numéricas de 4 dígitos deben estar cifradas en la base de datos.
El acceso a la información debe ser restringido a usuarios autenticados.
Persistencia de Datos

Toda la información debe ser almacenada en una base de datos en formato binario, asegurando su persistencia y disponibilidad.
Usabilidad

La interfaz debe ser intuitiva y fácil de navegar para los usuarios.
Los botones y enlaces deben estar claramente etiquetados y ser fácilmente accesibles.
Rendimiento

La aplicación debe cargarse rápidamente y responder de manera eficiente a las acciones del usuario.
La generación de archivos y el procesamiento de datos deben realizarse en un tiempo razonable.
Compatibilidad

La aplicación debe ser compatible con los principales navegadores web (Chrome, Firefox, Safari, Edge).
Debe ser accesible en dispositivos móviles y de escritorio.
Mantenimiento

El código debe estar bien documentado para facilitar futuras actualizaciones y mantenimientos.
La aplicación debe ser fácil de actualizar y depurar.