
![4e108c82-1f3f-4346-966a-d4bde44ec4b7_page-0001](https://github.com/user-attachments/assets/b49725d9-fde0-4b49-be3d-a52da556809f)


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
	{vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl64
	{vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;
	white-space:normal;}
.xl65
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl66
	{text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl67
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;
	white-space:normal;}
.xl68
	{text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl69
	{mso-number-format:"Short Time";
	text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl70
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;
	white-space:normal;}
.xl71
	{text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl72
	{text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
-->
</style>
</head>

<body link="#5F5F5F" vlink="#919191">


CONCEPTO | DESCRIPCION | OBSERVACIONES
-- | -- | --
USUARIOS | Representa Cuenta del sistema para jugadores o Entrenador, con roles definidos.. |  
EQUIPOS | Representa Conjunto de jugadores pertenecientes a una categoría específica, con un entrenador asignado. |  
JUGADORES | Representa Participante registrado en el equipo.  |  
ENTRENADORES | Representa Persona responsable de dirigir un equipo. |  
PARTIDOS | Representa Competición en la que participa el equipo, con contrincante y resultado. |  
ENTRENAMIENTOS | Representa Sesión de preparación programada para los jugadores de un equipo en fechas específicos. |  
ASISTENCIAS | Representa Registro de la presencia de jugadores en entrenamientos o partidos. |  
PAGOS | Representa Registro de los pagos realizados por los jugadores, fecha y monto. |  
EQUIPOS-PARTIDOS | Un equipo tiene varios jugadores, un jugador pertenece a un solo equipo. | 
EQUIPOS-ENTRENADORES | Un equipo tiene un solo entrenador asignado. |  
JUGADORES-PAGOS | Un jugador puede realizar varios   pagos. | 
JUGADORES-ASISTENCIAS | Un jugador puede tener muchas asistencias registradas en entrenamientos o partidos. |
PARTIDOS-ASISTENCIAS | Un partido puede tener muchas asistencias registradas de jugadores que participaron. | 
ENTRENAMIENTOS-ASISTENCIAS | Un entrenamiento puede tener muchas asistencias de jugadores. | 
USUARIOS-PARTIDOS | Un usuario puede consultar los partidos en los que ha sido registrado. |
USUARIOS-ENTRENAMIENTOS | Un usuario puede consultar los entrenamientos en los que está inscrito. | 
USUARIOS-ASISTENCIAS | Un usuario puede consultar los entrenamientos en los que está inscrito. | 
USUARIOS-PAGOS | Un usuario puede registrar el pago de muchos jugadores | 

</body>

</html>
