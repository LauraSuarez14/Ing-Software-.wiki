|campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre | Suma de los puntos de cada equipo |
|Descripción | El sistema El sistema debe realizar la suma detallada de los resultados y goles de los partidos jugados para actualizar de manera precisa la tabla de posiciones del campeonato |
|Datos de entrada |Nombre equipo, resultado de goles, resultado partido, nombre jugador que marcó gol|
|Datos de salida |N/A|
|Actor | Sistema |
|Base de requerimiento | RQ06|
|Condiciones previas | existencia de los equipos, existencia del partido|
|Postcondiciones |N/A|
|Mockup| N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| Actor | Sistema |
|:---   |:---     |
|       |1. El sistema obtiene el acceso a los resultados de los partidos del equipo. |
|       |2. El sistema deberá sumar los resultados de los partidos jugados. |
|       | 3. El sistema muestra la tabla de posiciones actualizada.|
|4. El administrador puede observar la tabla actualizada.       |  |

Excepciones 
--------------------------------------------------------------------------------------------------------------------------------------------------
| Paso  |  Solución |
|:---  | :---  |
|1.  En caso de que el sistema no tenga acceso a los resultados de los partidos|Se muestra un mensaje de error "No se ha podido ingresar a los resultados, intente nuevamente" y se le solicita al administrador intentar nuevamente      |