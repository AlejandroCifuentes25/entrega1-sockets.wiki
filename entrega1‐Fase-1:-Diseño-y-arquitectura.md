

# Fase 1: Diseño y arquitectura

## Descripción del problema:

 En las organizaciones de hoy en dia, tener el control de su infraestructura teconlogica es sumamente importante para el rendimiento optimo de la organizacion. El problema se genera cuando los servidores y estaciones de trabajo tienen problemas de sobreuso de procesamiento (CPU) o agotamiento de memoria (RAM) de manera espontanea, lo cual puede generar lentitud y caidas de los servicios. Para disminuir esto, se debe de elaborar e implementar un sistema de monitoreo distribuido que tiene la capacidad de recopilar continuamente las metricas de uso de la CPU y RAM de multiples maquinas de forma remota. El sistema debera tener la capacidad de centralizar la informacion en un unico punto y alertar sobre eventos criticos, asi, permitiendo a los adminitradores de visualizar el estado general de la infraestructura tomar decisiones preventivas o correctivas.

## Arquitectura propuesta y entidades participantes: 

El sistema utilizará una arquitectura centralizada basada en el modelo cliente-servidor, donde un servidor central actúa como intermediario entre las fuentes de información y los consumidores de la misma. No existirá comunicación directa entre los nodos monitoreados y los clientes.

las entidades participantes en la arquitectura son:

**Nodos (Agentes de Monitoreo):** Son procesos que se ejecutan en las máquinas que conforman la infraestructura tecnológica. Su función es registrarse en el sistema y enviar periódicamente métricas de telemetría. Además, son responsables de identificar eventos críticos y enviarlos inmediatamente.

**Servidor Central:** Es el núcleo del sistema. Sus responsabilidades incluyen: recibir y aceptar el registro de nuevos nodos, recolectar y almacenar temporalmente las métricas y eventos enviados por estos, autenticar a los usuarios administradores, y atender de manera concurrente las consultas de los clientes.

**Clientes de Administración:** Es la interfaz utilizada por los administradores. Se conectan al Servidor Central para consultar y visualizar de manera sencilla el estado instantáneo de los nodos de la red, así como un historial reciente del comportamiento de la CPU y RAM.

## Tipos de mensajes:

**1.** Mensajes de Control y Gestión de Nodos

**Mensaje de Registro (REGISTER):**

**Emisor:** Nodo.

**Receptor:** Servidor Central.

**Propósito:** Notificar la presencia de un nuevo nodo en la red e inscribir su identificador único dentro de la tabla de nodos activos del servidor.

**Mensaje de Confirmación de Registro (REGISTER_ACK):**

**Emisor:** Servidor Central.

**Receptor:** Nodo.

**Propósito:** Confirmar al nodo que ha sido registrado con éxito y que está autorizado para comenzar a enviar métricas.

**2.** Mensajes de Telemetría y Alertas

**Mensaje de Telemetría Periódica (TELEMETRY):**

**Emisor:** Nodo.

**Receptor:** Servidor Central.

**Propósito:** Reportar las métricas instantáneas de rendimiento (porcentaje de uso de CPU y memoria RAM). Se envía a intervalos de tiempo predefinidos.

**Mensaje de Evento Crítico / Alarma (EVENT):**

**Emisor:** Nodo.

**Receptor:** Servidor Central.

**Propósito:** Reportar situaciones anormales de forma inmediata, tales como la superación de un umbral de seguridad.

**3.** Mensajes de Consulta del Cliente

**Mensaje de Consulta de Estado Instantáneo (QUERY_STATUS):**

**Emisor:** Cliente de Administración.

**Receptor:** Servidor Central.

**Propósito:** Solicitar la lectura más reciente de un nodo específico o de todos los nodos activos.

**Mensaje de Consulta de Histórico (QUERY_HISTORY):**

**Emisor:** Cliente de Administración.

**Receptor:** Servidor Central.

**Propósito:** Solicitar al menos los últimos 5 registros históricos almacenados en el servidor para un nodo determinado.

**4.** Mensajes de Respuesta y Notificación de Estado

**Mensaje de Respuesta de Datos (DATA_RESPONSE):**

**Emisor:** Servidor Central.

**Receptor:** Cliente de Administración.

**Propósito:** Entregar la información solicitada en las consultas.

**Mensaje de Error (ERROR_RESPONSE):**

**Emisor:** Servidor Central (o entidades receptoras).

**Receptor:** Nodo o Cliente.

**Propósito:** Notificar que ocurrió una excepción, como un identificador de nodo inexistente, formato de mensaje mal formado o comando no soportado.

## Sintaxis preliminar:

El protocolo opera sobre texto ASCII. Cada mensaje consta de un encabezado y un cuerpo separados por el delimitador tubería (|), y finaliza obligatoriamente con el carácter de nueva línea (\n), el cual sirve como delimitador de trama para el socket:

```text
  COMANDO|ORIGEN|PARAMETRO_1|PARAMETRO_2|...|PARAMETRO_N\n
  ```

**COMANDO:** Cadena en mayúsculas que identifica la primitiva del servicio.

**ORIGEN:** Identificador de la entidad emisora (ej. NODE_1, CLIENT_ADMIN).

**PARAMETROS:** Datos dependientes del tipo de comando.

## Reglas básicas de comunicación

Las reglas de procedimiento determinan el orden, los requisitos previos y el comportamiento esperado de las entidades al intercambiar mensajes:

**1.** Establecimiento de la conexión:

Toda comunicación entre las entidades (Nodo $\rightarrow$ Servidor y Cliente $\rightarrow$ Servidor) debe establecer previamente una conexión orientada a flujo mediante TCP.

 No existe comunicación directa entre Nodos y Clientes; cualquier intercambio de datos siempre pasa a través del Servidor Central.

**2.** Ciclo de vida del Nodo

1. **Fase de Registro Obligatorio:** Antes de poder enviar cualquier tipo de métrica o alerta, el Nodo debe enviar un mensaje de registro (REG).

2. **Autorización:** El Servidor Central verifica la identidad del nodo, lo añade a la lista de nodos activos y responde con una confirmación (REG_ACK). Si el nodo no se registra exitosamente, no puede transmitir datos.

3. **Transmisión Periódica:** Una vez registrado, el nodo enviará métricas periódicas (DATA) según un intervalo de tiempo configurado.

4. **Envío Asíncrono de Eventos:** Si se detecta una condición anómala, el nodo emitirá inmediatamente un mensaje de alarma (ALARM), interrumpiendo o priorizando este evento sobre la telemetría regular.

 3. Ciclo de vida del Cliente de Administración

1. **Consulta bajo Demanda:** El Cliente puede solicitar información al Servidor Central en cualquier momento mediante comandos de consulta (GET), indicando si desea el estado instantáneo o el histórico de un nodo específico.

2. **Espera de Respuesta:** Tras emitir una consulta, el Cliente espera de forma síncrona la respuesta del Servidor (RESP) o un reporte de error (ERR) en caso de que el nodo consultado no exista o no tenga registros.

 4. Manejo de Errores y Excepciones

 **Mensajes Mal Formados:** Si el Servidor recibe un mensaje que no cumple con el formato delimitado por pipes (|) o no termina con \n, responderá con un mensaje de error y descartará la petición.

 **Nodos Desconocidos:** Si un cliente solicita datos de un nodo no registrado, el servidor responderá con un error indicando que el recurso no fue encontrado.

 **Cierre Inesperado de Conexión:** Si el socket de un nodo o cliente se cierra repentinamente, el servidor debe liberar los recursos asociados a ese hilo y registrar el evento en sus archivos de log.

## Maquinas de estado:

Para modelar formalmente el comportamiento y la lógica del protocolo, se definen las máquinas de estado finito (FSM) para cada una de las entidades participantes.

**1. Nodo (Agente de Monitoreo)**

 **Estado DESCONECTADO:** Es el punto de partida. El nodo no tiene enlace de red con el servidor.

   *Transición:* Intenta abrir la conexión TCP con el servidor. Al conectarse, envía el mensaje REG y pasa al estado ESPERANDO_REGISTRO.

 **Estado ESPERANDO_REGISTRO:** El nodo ya envió su identificación y se encuentra a la espera de autorización.

   *Transición 1 (Éxito):* Si recibe REG_ACK, pasa al estado OPERATIVO.

  *Transición 2 (Fallo / Timeout):* Si recibe ERR o se agota el tiempo de espera, cierra el socket y regresa a DESCONECTADO para reintentar más adelante.

 **Estado OPERATIVO:** Es el modo de funcionamiento continuo del nodo.

   *Transición por temporizador:* Cada vez que expira su temporizador local (por ejemplo, cada 5 segundos), lee el uso de CPU/RAM, envía el mensaje DATA y permanece en OPERATIVO.

  *Transición por evento:* Si detecta que la CPU o la RAM superan el umbral crítico (ej. > 90%), genera y envía de inmediato un mensaje ALARM, permaneciendo en OPERATIVO.

   *Transición por error:* Si se pierde la conexión o el servidor cierra el socket, regresa a DESCONECTADO.

 **DESCONECTADO**: Estado inicial. El nodo no tiene comunicación con el servidor central.

 **ESPERANDO_REGISTRO**: El nodo ha abierto el socket TCP y envió el mensaje REG. Permanece a la espera de la confirmación REG_ACK.

 **REGISTRADO_ACTIVO**: El nodo está formalmente dado de alta en el sistema. En este estado ejecuta dos acciones:

   Envía periódicamente el mensaje DATA cada vez que vence su temporizador interno.

   Pasa brevemente a GENERANDO_ALARMA para emitir un mensaje ALARM si los recursos superan los límites configurados.


**2. Máquina de Estados del Servidor Central (Por Hilo de Conexión)**

El servidor central maneja las conexiones entrantes de forma concurrente. Cada hilo o sesión sigue el siguiente ciclo:

**Estado LISTENING (Escucha):** El servidor mantiene su socket principal pasivo a la espera de nuevas conexiones.

**Transición:** Al recibir una solicitud entrante mediante accept(), crea un hilo o proceso dedicado y pasa al estado IDENTIFICANDO_CONEXION.
Estado IDENTIFICANDO_CONEXION: El servidor aceptó la conexión TCP, pero aún desconoce si el cliente es un nodo o una consola de administración.

**Transición a Nodo:** Si el primer mensaje recibido es un REG válido, almacena el nodo en la lista de activos, responde REG_ACK y pasa a MODO_NODO.

**Transición a Cliente:** Si el primer mensaje es una solicitud de lectura GET, valida la consulta y pasa a MODO_CLIENTE.

**Transición por error:** Si recibe un mensaje desconocido o mal formado, responde ERR, cierra la conexión y finaliza el hilo.

**Estado MODO_NODO:** Sesión activa con un agente de monitoreo.

Comportamiento: Permanece leyendo datos del socket. Cada vez que llega un mensaje DATA, actualiza las métricas instantáneas y el historial. Si llega un mensaje ALARM, registra la alerta en el log.
Transición: Si el socket reporta fin de archivo (desconexión) o error de red, marca el nodo como inactivo, libera los recursos y cierra la sesión.
Estado MODO_CLIENTE: Sesión activa con una interfaz de administración.

Comportamiento: Atiende peticiones GET. Si la petición es válida y el nodo consultado existe, construye y envía la respuesta RESP con los datos o historial correspondiente. Si el nodo no existe, responde con ERR.
Transición: Al terminar la consulta o si el cliente cierra la conexión, se liberan los recursos del socket.

**3. Cliente de Administración**

El cliente sigue un flujo sencillo de consulta y visualización:

**Estado DESCONECTADO:** La aplicación está abierta pero sin sesión establecida con el servidor central.

**Transición:** El usuario o la interfaz inicia la conexión TCP al servidor y pasa a CONECTADO_IDLE.

**Estado CONECTADO_IDLE (En reposo):** Conexión establecida y lista para realizar peticiones.

**Transición:** Cuando el usuario solicita ver el estado o el historial de un nodo, se envía la trama GET y se pasa a ESPERANDO_RESPUESTA.
Estado ESPERANDO_RESPUESTA: Espera síncrona de datos desde el servidor.

Transición 1: Si llega la respuesta RESP, se procesa la información, se actualiza la interfaz gráfica o de consola y regresa a CONECTADO_IDLE.

Transición 2: Si llega un mensaje ERR, se muestra el mensaje de fallo al usuario y regresa a CONECTADO_IDLE.

Transición 3: Si el servidor se desconecta abruptamente, se notifica el fallo de red y pasa a DESCONECTADO.

## Análisis preliminar sobre el uso de TCP y UDP:

Para este sistema se evaluó el uso de UDP para el envío periódico de CPU y RAM, ya que la pérdida ocasional de una métrica no es grave al actualizarse constantemente. Sin embargo, UDP no garantiza la entrega de eventos críticos como las alarmas por saturación ni los registros de nuevos nodos, lo que obligaría a programar retransmisiones y confirmaciones manuales en la capa de aplicación, complicando innecesariamente el desarrollo.

Por lo tanto, se seleccionó TCP como el protocolo de transporte adecuado para todas las entidades. TCP garantiza entrega confiable, orden en las consultas de historiales y permite que el servidor detecte desconexiones de nodos de forma directa cuando el socket se cierra. De esta manera se asegura la integridad de las alertas críticas y se simplifica la arquitectura del servidor central utilizando un único mecanismo de comunicación.
 