

# Fase 1: Diseño y arquitectura

**Descripción del problema:**

 En las organizaciones de hoy en dia, tener el control de su infraestructura teconlogica es sumamente importante para el rendimiento optimo de la organizacion. El problema se genera cuando los servidores y estaciones de trabajo tienen problemas de sobreuso de procesamiento (CPU) o agotamiento de memoria (RAM) de manera espontanea, lo cual puede generar lentitud y caidas de los servicios. Para disminuir esto, se debe de elaborar e implementar un sistema de monitoreo distribuido que tiene la capacidad de recopilar continuamente las metricas de uso de la CPU y RAM de multiples maquinas de forma remota. El sistema debera tener la capacidad de centralizar la informacion en un unico punto y alertar sobre eventos criticos, asi, permitiendo a los adminitradores de visualizar el estado general de la infraestructura tomar decisiones preventivas o correctivas.

**Arquitectura propuesta y entidades participantes:** 

El sistema utilizará una arquitectura centralizada basada en el modelo cliente-servidor, donde un servidor central actúa como intermediario entre las fuentes de información y los consumidores de la misma. No existirá comunicación directa entre los nodos monitoreados y los clientes.

las entidades participantes en la arquitectura son:

**Nodos (Agentes de Monitoreo):** Son procesos que se ejecutan en las máquinas que conforman la infraestructura tecnológica. Su función es registrarse en el sistema y enviar periódicamente métricas de telemetría. Además, son responsables de identificar eventos críticos y enviarlos inmediatamente.

**Servidor Central:** Es el núcleo del sistema. Sus responsabilidades incluyen: recibir y aceptar el registro de nuevos nodos, recolectar y almacenar temporalmente las métricas y eventos enviados por estos, autenticar a los usuarios administradores, y atender de manera concurrente las consultas de los clientes.

**Clientes de Administración:** Es la interfaz utilizada por los administradores. Se conectan al Servidor Central para consultar y visualizar de manera sencilla el estado instantáneo de los nodos de la red, así como un historial reciente del comportamiento de la CPU y RAM.

**Tipos de mensajes:**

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

**Sintaxis preliminar:**

Estructura General del Protocolo

El protocolo opera sobre texto ASCII. Cada mensaje consta de un encabezado y un cuerpo separados por el delimitador tubería (|), y finaliza obligatoriamente con el carácter de nueva línea (\n), el cual sirve como delimitador de trama para el socket:

```text
  COMANDO|ORIGEN|PARAMETRO_1|PARAMETRO_2|...|PARAMETRO_N\n
  ```

**COMANDO:** Cadena en mayúsculas que identifica la primitiva del servicio.

**ORIGEN:** Identificador de la entidad emisora (ej. NODE_1, CLIENT_ADMIN).

**PARAMETROS:** Datos dependientes del tipo de comando.

