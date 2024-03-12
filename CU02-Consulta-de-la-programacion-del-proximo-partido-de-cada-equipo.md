|campo | Información|
|:--- |:---   |
|Autor |Felipe Ortegon - 29/02/2024 | 
|Nombre | Consulta de la programación del próximo partido de cada equipo |
|Descripción | Permite a los usuarios consultar fecha y lugar donde se disputara el próximo partido mostrando el equipo local, el equipo visitante, el estadio en el que se jugará y la fecha en el que se jugará el partido|
|Datos de entrada |Nombre equipo local, nombre del equipo visitante|
|Datos de salida |Nombre equipo local, nombre del equipo visitante, fecha partido, lugar partido.|
|Actor | Usuario |
|Base de requerimiento | RQ03|
|Condiciones previas | Existencia del equipo, estadio del equipo |
|Postcondiciones | N/A|
|Mockcup | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| autor | sistema |
|:---   |:---     |
|1. El administrador del sistema ingresa al sistema.       ||
|2. El administrador selecciona la opción de "Ver Programación de Partidos".       ||
|       |3. El sistema muestra una lista de los partidos programados de cada equipo, para cada partido, se muestra el equipo local, el equipo visitante, el estadio y la fecha del partido.|

Excepciones 
--------------------------------------------------------------------------------------------------------------------------------------------------
| Paso  |  Solución |
|:---  | :---  |
|3.  En caso de que el sistema esté en mantenimiento o no disponible.|Se notifica al cliente sobre la situación y se proporciona información adicional, como la hora estimada de restablecimiento del servicio.      |