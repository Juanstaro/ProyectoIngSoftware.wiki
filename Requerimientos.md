<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Mostrador%201/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Mostrador%201/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Codigo | Descripcion | Rol | Usuario   funcional
-- | -- | -- | --
RQ-01 | Presentar   al jugador dos opciones principales: "Ingresar" o   "Registrarse". Si ya tienes una cuenta, puedes iniciar sesión; si   eres nuevo, puedes crear una cuenta para empezar a disfrutar de las   funcionalidades. | Jugador | Diego/   Juan
RQ-02 | el   usuario jugador debe ingresar su correo electrónico y una contraseña numérica   de 4 dígitos. Si las credenciales no son válidas, el sistema debe mostrar una   alerta indicándote que hay un error en los datos proporcionados. | Jugador | Diego/   Juan
RQ-03 | el   usuario jugador sino esta registrado en el sistema debe que ingrese su   nombre, contraseña, correo electrónico y fecha de nacimiento. Si el jugador   no cumple con la edad requerida por el club, mostrar una alerta informándole   de la restricción.          Clasificar al jugador según su edad:     Niños: de 5 a 12 años     Jóvenes: de 13 a 17 años     Adultos: de 18 a 40 años     Permitir que el jugador solo acceda a las opciones correspondientes a su   categoría y restringir el acceso a las demás. | Jugador | Diego/   Juan
RQ-04 | mostrar   al usurio jugador la Página Principal del Jugador     Una vez que el jugador haya iniciado sesión, mostrar las opciones de   entrenamientos y partidos. Al pasar el cursor sobre cada opción, desplegar un   menú con dos subopciones:          Entrenamientos: "Programar Entrenamientos" y "Mis   Entrenamientos"     Partidos: "Programar Partidos" y "Mis Partidos" | Jugador | Diego/   Juan
RQ-05 | Permitir   programar entrenamientos:     Facilitar al jugador la selección de una fecha en el calendario para   programar un entrenamiento en su categoría correspondiente. Después de elegir   la fecha, ofrecer un botón "Agendar" para registrar el entrenamiento   y un botón "Volver" para regresar a la página principal. | Jugador | Diego/   Juan
RQ-06 | Mostrar   la lista de entrenamientos del jugador     Presentar una lista de los entrenamientos programados por el jugador,   incluyendo fechas y categorías. Incluir un botón "Volver" para   regresar a la página principal. | Jugador | Diego/   Juan
RQ-07 | Permitir   programar partidos     Habilitar al jugador para seleccionar una fecha en el calendario y   programar un partido en su categoría correspondiente. Después de seleccionar   la fecha, ofrecer un botón "Agendar" para registrar el partido y un   botón "Volver" para regresar a la página principal. | Jugador | Diego/   Juan
RQ-08 | Mostrar   la lista de partidos del jugador     Presentar una lista de los partidos programados por el jugador, mostrando   fechas y categorías. Incluir un botón "Volver" para regresar a la   página principal. | Jugador | Diego/   Juan
RQ-09 | Mostrar   mensajes de alerta en la aplicación     Informar al jugador mediante alertas según las acciones realizadas:          Categoría no válida: Si el jugador intenta inscribirse en un entrenamiento   o partido que no corresponde a su categoría de edad, mostrar una alerta   indicando que no cumple con la edad necesaria, aunque tenga una suscripción   activa.     Partido/Entrenamiento programado con éxito: Si el jugador tiene una   suscripción activa y está en la categoría correcta, confirmar el registro   exitoso con un mensaje de éxito.     Partido/Entrenamiento no agendado - Renovar suscripción: Si el jugador no   tiene una suscripción activa, mostrar un mensaje indicando que debe renovar   su suscripción para poder agendar entrenamientos o partidos. | Jugador | Diego/   Juan
RQ-10 | Mostrar   la página principal del entrenador     Permitir al entrenador gestionar entrenamientos, partidos, jugadores y   asistencias. Al pasar el ratón sobre cada opción, desplegar un menú con   subopciones:          Entrenamientos: "Lista de entrenamientos" y "Crear   entrenamiento"     Partidos: "Lista de partidos" y "Crear partido"     Jugadores: "Ver lista" y "Registrar pago"     Asistencias: "Asistencia de entrenamientos" y "Asistencia de   partidos" | Entrenador | Diego/   Juan
RQ-11 | Mostrar   la lista de entrenamientos del entrenador     Presentar una lista de entrenamientos por fechas y categorías, con la   opción de seleccionar un entrenamiento para ver detalles.          Incluir un botón "Seleccionar" para acceder a la página de   detalles de inscritos.     Añadir un botón "Volver" para regresar a la página principal. | Entrenador | Diego/   Juan
RQ-12 | Mostrar   los detalles de entrenamientos seleccionados     Mostrar una lista de los jugadores inscritos en un entrenamiento, con su   nombre y categoría.          Incluir un botón "Volver" para regresar a la página principal. | Entrenador | Diego/   Juan
RQ-13 | Permitir   la creación de entrenamientos     Permitir al entrenador ingresar la fecha y categoría de un nuevo   entrenamiento.          Mostrar alertas si la información es incorrecta, solicitando   correcciones.     Incluir un botón "Crear" para registrar el entrenamiento, que   estará disponible para que los jugadores lo seleccionen.     Mostrar un mensaje de éxito al crear el entrenamiento. | Entrenador | Diego/   Juan
RQ-14 | Mostrar   la lista de partidos del entrenador     Presentar una lista de partidos por fechas y categorías, con la opción de   seleccionarlos.          Incluir un botón "Seleccionar" para ver los detalles de los   jugadores inscritos.     Añadir un botón "Volver" para regresar a la página principal. | Entrenador | Diego/   Juan
RQ-15 | Mostrar   los detalles de partidos seleccionados     Mostrar los jugadores inscritos en un partido, con su nombre y   categoría.          Incluir un botón "Volver" para regresar a la página principal. | Entrenador | Diego/   Juan
RQ-16 | Permitir   la creación de partidos     Habilitar al entrenador para ingresar la fecha y categoría de un nuevo   partido.          Mostrar alertas si la información es incorrecta, solicitando   correcciones.     Incluir un botón "Crear" para registrar el partido, que aparecerá   en la lista de partidos para los jugadores.     Mostrar un mensaje de éxito al crear el partido. | Entrenador | Diego/   Juan
RQ-17 | Mostrar   la lista de jugadores     Presentar la lista de jugadores inscritos en el club, junto con su   categoría y estado de suscripción (activa o inactiva).          Organizar la información en columnas: nombre, categoría, estado de   suscripción, y una casilla de color verde o rojo según el estado. | Entrenador | Diego/   Juan
RQ-18 | Permitir   registrar pagos     Facilitar al entrenador el registro de pagos en efectivo, ingresando el   nombre del jugador, el monto y la fecha del pago.          Al registrar el pago, cambiar automáticamente el estado de suscripción del   jugador a activo por el resto del mes.     Incluir un botón "Registrar pago" para actualizar el estado del   jugador. | Entrenador | Diego/   Juan
RQ-19 | Mostrar   la asistencia a entrenamientos     Presentar la lista de asistencia de los jugadores a los entrenamientos,   organizada por fecha y categoría.          Incluir un botón "Seleccionar" para acceder a los detalles de   asistencia.     Añadir un botón "Volver" para regresar a la página principal. | Entrenador | Diego/   Juan
RQ-20 | Mostrar   los detalles de asistencia a entrenamientos     Mostrar los nombres de los jugadores y su estado de asistencia (verde si   asisten, rojo si no).     Incluir un botón "Volver" para regresar a la página principal. | Entrenador | Diego/   Juan
RQ-21 | Mostrar   la asistencia a partidos     Mostrar la lista de asistencia a partidos, organizada por fecha y   categoría.     Incluir un botón "Seleccionar" para ver los detalles de   asistencia.     Añadir un botón "Volver" para regresar a la página principal. | Entrenador | Diego/   Juan
RQ-22 | Mostrar   los detalles de asistencia a partidos     Presentar los nombres de los jugadores que asistirán al partido y su estado   de asistencia (verde si asisten, rojo si no). | Entrenador | Diego/   Juan



</body>

</html>


