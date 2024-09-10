# Requisitos Funcionales
### Página de Creación de Cuenta

- Permitir a los nuevos usuarios crear una cuenta ingresando un nombre y una clave numérica de 4 dígitos.
- Al hacer clic en el botón "Crear", almacenar la información en la base de datos para que el usuario pueda acceder en futuras sesiones con los mismos datos.
- Garantizar que la información asociada a cada usuario sea exclusiva para ese usuario.
- Bloquear el acceso si se ingresa una clave incorrecta hasta que se ingrese la clave correcta.
- Redirigir al usuario a la Página 2 tras una creación de cuenta exitosa.

### Página 2: Menú Principal

- Incluir tres botones: "Entrenar", "Partidos", y "Asistencias".
- Redirigir al usuario a la página correspondiente al hacer clic en cualquiera de estos botones.

### Página de Partidos

- agregar un titulo a la página como "Categorías" y presentar cuatro botones: "Niños", "Adolescentes", "Adultos", y "Salir".
- Redirigir al usuario a la Página 2 al hacer clic en el botón "Salir".
- Llevar al usuario a la Página de Categoría correspondiente al hacer clic en los botones de categorías.

### Página de Categoría

- Solicitar tres datos en cada categoría (Niños, Adolescentes, Adultos):
1. Nombre del equipo.
2. Información de 5 jugadores (posición, fecha de nacimiento, número de identificación).
3. Información del entrenador (nombre, experiencia).
- Incluir dos botones:
1. "Inscripción por partido: $30,000", que redirige a la Página de Pago.
2. "Cancelar", que regresa a la Página 2.

### Página de Pago

- Pedir los siguientes datos:
1. Nombre completo.
2. Número de identificación.
3. Número de celular.
- Ofrecer los botones:
1. "Pagar", que redirige a la Página de Facturación.
2. "Cancelar", que regresa a la Página 2.

### Página de Facturación

- Generar un archivo de factura con los datos del cliente (nombre, identificación, celular), junto con la fecha, hora, y un número de posición asignado para el partido.
- Incluir el nombre de la empresa "D Y J S.A.S." y un mensaje sobre la pérdida por W si el equipo no asiste completo.
- Mostrar automáticamente el equipo registrado en la Página de Asistencias tras la facturación.

### Página de Asistencias

- Agregar un titulo a la página como "Asistencias" y mostrar una tabla con la información de los equipos que han pagado, organizados por posición en la factura.
- Hacer que cada fila (partido) sea un botón que redirige a la Página de Asistencia Partido.
- Incluir un botón "Partidos Jugados" que lleva a una tabla con el historial de partidos jugados.

### Página de Asistencia Partido

- Mostrar los dos equipos programados para jugar según la posición en la factura.
- Permitir seleccionar "SI ASISTIÓ" con un clic y "NO ASISTIÓ" con un doble clic frente al nombre de cada equipo.
- Guardar la información en un archivo de texto y actualizar la Página de Asistencias en la sección de "Partidos Jugados" al hacer clic en el botón "Registrar".

### Página de Entrenamiento

- Agregar un Titulo la página como "Entrenamiento" y ofrecer los botones:
1. "Niños"
2. "Adolescentes"
3. "Adultos"
4. "Registro de Entrenamiento"
5. "Salir", que regresa a la Página 2.
- Generar un archivo de texto con el nombre del usuario, un mensaje de asistencia al entrenamiento, junto con una fecha, hora y ubicación (información aleatoria) al seleccionar una categoría.
- Guardar la información en la sección Registro de Entrenamiento y mostrarla en una tabla organizada por fechas.

# Requisitos No Funcionales

### Seguridad

- Asegurar que la información del usuario sea segura y confidencial.
- Cifrar las claves numéricas de 4 dígitos en la base de datos.

### Persistencia de Datos

- Almacenar la información en una base de datos en formato binario, garantizando su persistencia y disponibilidad.

### Usabilidad

- Diseñar una interfaz intuitiva y fácil de navegar para los usuarios.
- Etiquetar claramente los botones y enlaces y hacerlos fácilmente accesibles.

### Rendimiento

- Cargar la aplicación rápidamente y responder de manera eficiente a las acciones del usuario.
- Realizar la generación de archivos y el procesamiento de datos en un tiempo razonable.

### Compatibilidad

- Asegurar que la aplicación sea compatible con los principales navegadores web (Chrome, Firefox, Edge).







