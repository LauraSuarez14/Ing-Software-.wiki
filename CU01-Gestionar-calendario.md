|campo | Información|
|:--- |:---   |
|Autor | Laura Suárez 29/02/2024 | 
|Nombre | Gestionar calendario |
|Descripción |Permite a los administradores sortear las fechas de todos contra todos con un número par de equipos y generar el calendario de partidos de manera equitativa y aleatoria, asegurando que cada equipo tenga un número igual de partidos en casa y como visitante, evitando posibles desequilibrios en la competencia.|
|Datos de Entrada |Nombre del equipo, Nombre del estadio|
|Datos de salida |N/A|
|Actor | Usuario |
|Base de requerimiento | RQ02|
|Condiciones previas | Existencia del equipo, número par de equipos |
|Postcondiciones | Mostrar mensaje para saber si se pudo crear o no el calendario de los partidos.En caso de exito se mostrará el siguiente mensaje. "El calendario de partidos se ha generado exitosamente y está listo para su revisión.", en caso de fracaso, se mostrará el siguiente mensaje "No se pudo generar el calendario de partidos. Por favor, revisa la configuración del torneo y vuelve a intentarlo." |
|Mockup | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| Actor | Sistema |
|:---   |:---     |
| 1. El administrador del sistema ingresa al sistema.       ||
|2. El administrador selecciona la opción de "Generar Calendario de Partidos".       | |
|       |3. El sistema verifica que el número de equipos sea par. |
||4. El sistema genera el calendario de partidos de todos contra todos, asignando fechas, lugar y equipos enfrentados para cada fecha.        |

Excepciones 
--------------------------------------------------------------------------------------------------------------------------------------------------
| Paso  |  Solución |
|:---  | :---  |
|3. El número de equipos es impar        | El sistema notifica al administrador y detiene el proceso, sugiriendo la incorporación de un equipo adicional |
|4. El proceso de generación del calendario no puede llevarse a cabo por problemas técnicos o de configuración |El sistema muestra un mensaje de error detallando la naturaleza del problema. |