|campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre | Consulta de la programación de los partidos |
|Descripción | Permite a los usuarios consultar fecha y lugar donde se disputara el próximo partido de su equipo|
|Datos de entrada |Nombre del equipo|
|Datos de salida |nombre equipo, fecha partido, lugar partido.|
|Actor | Usuario |
|Base de requerimiento | RQ03|
|Condiciones previas | existencia del equipo, estadio del equipo |
|Postcondiciones | N/A|
|Mockcup | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| autor | sistema |
|:---   |:---     |
|       |1. El administrador del sistema ingresa al sistema.|
|       |2. El administrador selecciona la opción de "Ver Programación de Partidos".|
|       |3. El sistema muestra una lista de los partidos programados.|
|       |4. Para cada partido, se muestra el equipo local, el equipo visitante, el estadio y la fecha del partido.|