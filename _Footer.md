# REQUISITOS:


** 1. Requisitos Funcionales**

 **1.1. Registro de equipo:**

- El usuario ingresa los datos del equipo (nombre, categoría, jugadores, entrenador) en una página dedicada al registro.
- El equipo queda almacenado en el sistema con un identificador único.


** 1.2. Proceso de pago:**

- El usuario es redirigido a una página para completar el pago tras registrar el equipo.
- Se ofrecen varias opciones de pago, y tras completar el proceso, se genera un recibo.
- Los jugadores pueden consultar su historial de pagos y realizar pagos en línea desde una página de gestión de pagos.


** 1.3. Programación de entrenamientos:**

- En una página dedicada, el usuario puede seleccionar horarios de entrenamientos y confirmar la participación del equipo.


** 1.4. Gestión de partidos:**

- Los usuarios acceden a una página donde pueden inscribir al equipo en competiciones, ver calendarios de partidos.


** 1.5. Gestión de asistencia:**

- Los administradores pueden registrar y consultar la asistencia de jugadores en entrenamientos y partidos desde una página específica para esta función.


**2. Requisitos Técnicos:**

 **2.1. Plataforma de desarrollo:**

- La aplicación web debe ser desarrollada usando tecnologías estándar como HTML, CSS, lenguaje Java.
Se utilizará una base de datos relacional como MySQL para almacenar datos de equipos, jugadores, pagos, y asistencia.
Debe ser compatible con navegadores modernos como Chrome, Firefox, Safari y Edge.


**2.2. Seguridad:**

- Implementar autenticación segura (login de usuarios) y roles para diferentes tipos de usuarios (administradores y jugadores).


**3. Requisitos de Interfaz de Usuario:**

**3.1.Diseño intuitivo:**

- La interfaz debe ser sencilla y clara, con navegación fácil entre las páginas de registro de equipo, pagos, asistencia, entrenamientos y partidos.
- Usar un diseño responsivo para que la aplicación funcione bien en dispositivos móviles y computadoras.
-Deben implementarse mensajes claros para confirmaciones (registro completado, pago realizado) y errores (fallo en el pago, campos obligatorios incompletos).

**3.2. Tablas y gráficos:**

- En la página de gestión de asistencia y pagos, los datos deben mostrarse en tablas claras, y se pueden usar gráficos para mostrar tendencias de asistencia o pagos pendientes.