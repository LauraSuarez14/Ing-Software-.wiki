|campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre | Consulta de los resultados de los partidos |
|Descripción | Permite a los usuarios consultar resultado goles, jugador que hace el  gol o autogol, y minuto del gol (0 a 90).  de cualquier partido jugado por su equipo|
|Datos de entrada |N/A|
|Datos de salida |Nombre equipo local, nombre equipo visitante, resultado en goles, nombre del jugador que hace gol o autogol, minuto en el que se realiza el gol|
|Actor | Usuario |
|Base de requerimiento | RQ05|
|Condiciones previas | existencia del equipo local, existencia del equipo visitante |
|Postcondiciones | N/A|
|Mockup| N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| Actor | Sistema |
|:---   |:---     |
|1. El administrador del sistema ingresa al sistema.       | |
| 2. El administrador selecciona la opción de "Ver Resultados de Partidos".       ||
|       | 3. El sistema muestra una lista de los partidos jugados y sus resultados.|
|       | 4. Para cada partido, se muestra el resultado de goles, el jugador que hizo el gol (indicando si fue autogol) y el minuto del gol.|

Excepciones 
--------------------------------------------------------------------------------------------------------------------------------------------------
| Paso  |  Solución |
|:---  | :---  |
|3.  En caso de que el sistema esté en mantenimiento o no disponible.|Se notifica al cliente sobre la situación y se proporciona información adicional, como la hora estimada de restablecimiento del servicio.      |