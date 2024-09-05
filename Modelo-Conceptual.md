
***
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
![modelo conceptual](https://github.com/user-attachments/assets/c66d4cdd-98f6-4002-8aea-73d1e35e30d9)
![modelo conceptual](https://github.com/user-attachments/assets/d3125bb2-16d3-4a71-b0e8-050651fcb6e5)

-->
</style>
</head>

<body link="#5F5F5F" vlink="#919191">


CONCEPTO | DESCRIPCION | OBSERVACIONES
-- | -- | --
USUARIOS | Un usuario jugador puede consultar y   realizar varios pagos relacionados a su equipo. |  
EQUIPOS | Representa Conjunto de jugadores   pertenecientes a una categoría específica, con un entrenador asignado. |  
JUGADORES | Representa Participante registrado en   el equipo, con datos personales y posición en el equipo. |  
ENTRENADORES | Representa Persona responsable de   dirigir un equipo. |  
PARTIDOS | Representa Competición en la que   participa el equipo, con contrincante y resultado. |  
ENTRENAMIENTOS | Representa Sesión de preparación   programada para los jugadores de un equipo en fechas y horarios específicos. |  
ASISTENCIAS | Representa Registro de la presencia   de jugadores en entrenamientos o partidos. |  
PAGOS | Representa Registro de los pagos   realizados por los jugadores, con monto, fecha y estado. |  
EQUIPOS-PARTIDOS | Un equipo tiene varios jugadores, un   jugador pertenece a un solo equipo. | 1-N
EQUIPOS-ENTRENADORES | Un equipo tiene un solo entrenador   asignado. | 1-N
EQUIPOS-PAGOS | Un equipo puede tener muchos pagos   asociados, realizados por sus jugadores. | 1-N
EQUIPOS-JUGADORES | Un equipo puede tener muchos   jugadores, y cada jugador pertenece a un solo equipo. | 1-N
EQUIPO-ENTRENAMIENTOS | Un equipo puede tener varios   entrenamientos programados. | 1--1
JUGADORES-PAGOS | Un jugador puede realizar varios   pagos. | 1-N
JUGADORES-ASISTENCIAS | Un jugador puede tener muchas   asistencias registradas en entrenamientos o partidos. | 1-N
PARTIDOS-ASISTENCIAS | Un partido puede tener muchas   asistencias registradas de jugadores que participaron. | 1-N
ENTRENAMIENTOS-ASISTENCIAS | Un entrenamiento puede tener muchas   asistencias de jugadores. | 1-N
USUARIOS-EQUIPOS | Un usuario puede gestionar varios   equipos. Los jugadores consultan su equipo a través de su cuenta. | 1-N
USUARIOS-PARTIDOS | Un usuario puede consultar los   partidos en los que ha sido registrado. | 1-N
USUARIOS-ENTRENAMIENTOS | Un usuario puede consultar los   entrenamientos en los que está inscrito. | 1-N
USUARIOS-ASISTENCIAS | Un usuario puede consultar los   entrenamientos en los que está inscrito. | 1-N
USUARIOS-PAGOS | Un usuario puede consultar y realizar   varios pagos relacionados a su equipo. | 1-N



</body>

</html>
