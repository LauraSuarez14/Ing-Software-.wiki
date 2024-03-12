|Campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre | Consulta de la tabla de posiciones |
|Descripción |Permite a los usuarios consultar la tabla de posiciones actualizada, la cual mostrará goles a favor, goles en contra, diferencia de goles, partidos jugados, partidos perdidos, partidos empatados, partidos ganados y puntos de cada equipo, ordenados por puntos, goles a favor y partidos ganados.|
|Datos de entrada |Nombre del equipo, resultados partidos|
|Datos de salida |Tabla con nombre del equipo y GF-GC-GD-PJ-PP-PE-PG -Puntos. |
|Actor | Usuario |
|Base de requerimiento | RQ07|
|Condiciones previas | Existencia del equipo, existencia de los partidos jugados|
|Postcondiciones | N/A|
|Mockup | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| Actor | Sistema |
|:---   |:---     |
| 1. El administrador del sistema ingresa al sistema.       ||
| 2. El administrador selecciona la opción de "Ver Tabla de Posiciones".       ||
|       | 3. El sistema muestra una tabla con los equipos ordenados según los criterios especificados.|
|       | 4. Para cada equipo, se muestra la información detallada como goles a favor, goles en contra, diferencia de goles, partidos jugados, partidos perdidos, partidos empatados, partidos ganados y puntos.  |

Excepciones 
--------------------------------------------------------------------------------------------------------------------------------------------------
| Paso  |  Solución |
|:---  | :---  |
|1. En caso de que el sistema esté en mantenimiento o no disponible.|Se notifica al cliente sobre la situación y se proporciona información adicional, como la hora estimada de restablecimiento del servicio.      |