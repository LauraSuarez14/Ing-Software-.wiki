|campo | Información|
|:--- |:---   |
|Autor | | 
|Nombre | Gestionar Resultados |
|Descripción |Permite a administradores registrar partido por partido el resultado de goles, nombre del jugador que hace el gol o autogol, y el minuto en el que se realiza el gol (0 a 90)|
|Datos de entrada |Nombre de los equipos, resultado en goles, nombre del jugador que hace el gol o autogol, y el minuto en el que se realiza el gol|
|Datos de salida |N/A|
|Actor | Usuario |
|Base de requerimiento | RQ04|
|Condiciones previas | Existencia del equipo, se ha generado el calendario de partidos, existencia del partido jugado|
|Postcondiciones | Muestra un mensaje que confirme el registro de los resultados. El mensaje es "Se han registrado los resultados exitosamente"|
|Mockup| N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| Actor | Sistema |
|:---   |:---     |
| 1. El administrador del sistema ingresa al sistema.       ||
|2. El administrador selecciona la opción de "Registrar Resultado de Partido".       | |
|       | 3. El sistema solicita ingresar el resultado del partido, incluyendo los goles marcados por cada equipo y los jugadores que marcaron.|
|       | 4. El sistema verifica si algún gol fue autogol y lo marca en consecuencia.|
|       | 5. El sistema guarda el resultado del partido en la base de datos.|

Excepciones
--------------------------------------------------------------------------------------------------------------------------------------------
|Paso|Solución|
|:---   |:---     |
|5. La información recibida es incompleta o no cumple con los requisitos. |El sistema notifica al usuario responsable y solicita la corrección antes de proceder.  |
|3. Los datos no son válidos o no coinciden con el calendario. |El sistema informa al usuario sobre el error y solicita la corrección.  |
