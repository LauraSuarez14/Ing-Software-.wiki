|campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre | Consulta de la tabla de posiciones |
|Descripción |Permite a los usuarios consultar GF-GC-GD-PJ-PP-PE-PG -Puntos de su equipo|
|Datos de entrada |nombre del equipo, resultados partidos|
|Datos de salida |tabla con nombre del equipo y GF-GC-GD-PJ-PP-PE-PG -Puntos. |
|Actor | Usuario |
|Base de requerimiento | RQ07|
|Condiciones previas | existencia del equipo, existencia de los partidos jugados|
|Postcondiciones | N/A|
|Mockup | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| autor | sistema |
|:---   |:---     |
| 1. El administrador del sistema ingresa al sistema.       ||
| 2. El administrador selecciona la opción de "Ver Tabla de Posiciones".       ||
|       | 3. El sistema muestra una tabla con los equipos ordenados según los criterios especificados.|
|       | 4. Para cada equipo, se muestra la información detallada como goles a favor, goles en contra, diferencia de goles, partidos jugados, partidos perdidos, partidos empatados, partidos ganados y puntos.  |