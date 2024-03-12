|campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre | Suma de los puntos de cada equipo |
|Descripción | El sistema realiza la suma de los puntos de cada equipo para obtener la tabla actualizada|
|Datos de entrada |Nombre equipo, resultado de goles, resultado partido|
|Datos de salida |N/A|
|Actor | Sistema |
|Base de requerimiento | RQ06|
|Condiciones previas | existencia del equipo, existencia del partido|
|Postcondiciones | N/A|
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
|1.  En caso de que el sistema no tenga acceso a los resultados de los partidos|Se muestra un mensaje de error y se le solicita al administrador intentar nuevamente      |