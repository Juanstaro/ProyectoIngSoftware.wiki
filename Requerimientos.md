# Requisitos Funcionales

### Página de Creación de Cuenta

- El usuario solicita que la aplicación permita a los nuevos usuarios crear una cuenta ingresando un nombre y una clave numérica de 4 dígitos.
- Al hacer clic en el botón "Crear", la información debe ser almacenada en la base de datos para que el usuario pueda acceder en futuras sesiones con los mismos datos.
- La información asociada a cada usuario debe ser exclusiva para ese usuario.
- En caso de ingresar una clave incorrecta, el usuario no podrá acceder hasta que ingrese la clave correcta.
- Tras una creación de cuenta exitosa, el usuario debe ser redirigido a la Página 2.

### Página 2: Menú Principal

- El usuario requiere que esta página contenga tres botones: "Entrenar", "Partidos", y "Asistencias".
- Al hacer clic en cualquiera de estos botones, el usuario debe ser redirigido a la página correspondiente.

### Página de Partidos

- El usuario desea que esta página tenga el título "Categorías" y presente cuatro botones: "Niños", "Adolescentes", "Adultos", y "Salir".
- El botón "Salir" debe redirigir al usuario a la Página 2.
- Los botones de categorías deben llevar al usuario a la Página de Categoría correspondiente.

# Página de Categoría

- El usuario necesita que en cada categoría (Niños, Adolescentes, Adultos) se soliciten tres datos:
1. Nombre del equipo.
2. Información de 5 jugadores (posición, fecha de nacimiento, número de identificación).
3. Información del entrenador (nombre, experiencia).
- Esta información debe guardarse en la base de datos y ser accesible únicamente para el usuario que la ingresó.
- También debe haber dos botones:
1. "Inscripción por partido: $30,000", que debe redirigir a la Página de Pago.
2. "Cancelar", que regresa a la Página 2.

### Página de Pago

- El usuario solicita que se pidan los siguientes datos:
1. Nombre completo.
2. Número de identificación.
3. Número de celular.
- Los botones disponibles deben ser:
1. "Pagar", que redirige a la Página de Facturación.
2. "Cancelar", que regresa a la Página 2.

### Página de Facturación

- El usuario requiere que se genere un archivo de factura con los datos del cliente (nombre, identificación, celular), junto con la fecha, hora, y un número de posición asignado para el partido.
- La factura debe incluir el nombre de la empresa "D Y J S.A.S." y un mensaje sobre la pérdida por W si el equipo no asiste completo.
- Al finalizar la facturación, el equipo registrado debe mostrarse automáticamente en la Página de Asistencias.

### Página de Asistencias

-El usuario desea que esta página tenga el título "Asistencias" y muestre una tabla con la información de los equipos que han pagado, organizados por posición en la factura.
- Cada fila (partido) debe ser un botón que redirige a la Página de Asistencia Partido.
- Debe haber un botón "Partidos Jugados" que lleva a una tabla con el historial de partidos jugados.

### Página de Asistencia Partido

- El usuario requiere que esta página muestre los dos equipos programados para jugar según la posición en la factura.
Frente al nombre de cada equipo, debe haber una casilla que permita seleccionar "SI ASISTIÓ" con un clic y "NO ASISTIÓ" con un doble clic.
El botón "Registrar" debe guardar la información en un archivo de texto y actualizar la Página de Asistencias en la sección de "Partidos Jugados".
Página de Entrenamiento

El usuario solicita que esta página tenga el título "Entrenamiento" y los siguientes botones:
"Niños", "Adolescentes", "Adultos".
"Registro de Entrenamiento".
"Salir", que regresa a la Página 2.
Al seleccionar una categoría, debe generarse un archivo de texto con el nombre del usuario, un mensaje de asistencia al entrenamiento, junto con una fecha, hora y ubicación (información aleatoria).
La información debe guardarse en la sección Registro de Entrenamiento y mostrarse en una tabla organizada por fechas.
Requisitos No Funcionales
Seguridad

El usuario requiere que la información del usuario sea segura y confidencial.
Las claves numéricas de 4 dígitos deben estar cifradas en la base de datos.
El acceso a la información debe estar restringido a usuarios autenticados.
Persistencia de Datos

La información debe ser almacenada en una base de datos en formato binario, garantizando su persistencia y disponibilidad.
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