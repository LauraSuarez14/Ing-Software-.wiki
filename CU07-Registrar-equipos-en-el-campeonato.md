|campo | Información|
|:--- |:---   |
|Autor |Laura Suarez 29/02/2024 | 
|Nombre |Registrar equipos en el campeonato|
|Descripción |  Permitir que los equipos se registren en el campeonato ingresando información esencial como nombre, uniforme, técnico, dirección y estadio en el que jugarán, asegurando un proceso detallado y eficiente.|
|Datos de entrada |Nombre, uniforme, técnico, dirección y estadio en el que jugarán.|
|Datos de salida |N/A|
|Actor | Equipo |
|Base de requerimiento | RQ01|
|Condiciones previas | El sistema está disponible y en estado de espera para el registro de equipos.|
|Postcondiciones | Muestra un mensaje que confirma el registro del equipo al campeonato. El mensaje dirá "El equipo ha sido registrado exitosamente"|
|Mockcup | N/A|

Flujo 
-----------------------------------------------------------------------------------------------------------------------------------------

| autor | sistema |
|:---   |:---     |
|1. El equipo accede al sistema de registro       ||
|       |2. El sistema presenta una interfaz de registro que solicita la información necesaria (nombre, uniforme, técnico, dirección y estadio en el que jugarán) para completar el proceso.|
|3. El equipo ingresa la información requerida en los campos designados. | |
| |4. El sistema valida la información ingresada para asegurar que cumple con los requisitos establecidos. |
| |5. Si la información es válida, el sistema registra al equipo en el campeonato y confirma el éxito del registro. |
|6. El equipo recibe una notificación o mensaje de confirmación. "El equipo ha sido registrado exitosamente" | |

Excepciones 
--------------------------------------------------------------------------------------------------------------------------------------------------
| Paso  |  Solución |
|:---  | :---  |
|1.  En caso de que el sistema esté en mantenimiento o no disponible.|Se notifica al cliente sobre la situación y se proporciona información adicional, como la hora estimada de restablecimiento del servicio.      |
|3. La información proporcionada es incorrecta o incompleta.  |El sistema notifica al equipo sobre los errores específicos y solicita la corrección antes de continuar. |
|4. La validación falla.|Se notifica al equipo sobre los problemas específicos y se proporciona orientación sobre cómo corregirlos.|