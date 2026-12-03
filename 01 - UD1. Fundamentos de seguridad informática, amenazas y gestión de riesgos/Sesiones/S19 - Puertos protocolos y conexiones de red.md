# S19 – Puertos, protocolos y conexiones de red

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque:** Identificación de servicios y exposición de sistemas  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Comprender la función de las direcciones IP y los puertos.
- Diferenciar TCP y UDP.
- Interpretar una conexión de red.
- Reconocer puertos conocidos y sus servicios habituales.
- Consultar conexiones en sistemas propios o autorizados.

## 2. Dirección IP y puerto

Una dirección IP identifica una interfaz de red dentro de un contexto de comunicación.

Un puerto identifica un punto lógico de comunicación asociado a un protocolo de transporte.

Ejemplo conceptual:

`192.0.2.10:443`

- `192.0.2.10`: dirección IP de destino.
- `443`: puerto de destino habitual de HTTPS sobre TCP.

La dirección y el puerto ayudan a determinar a qué equipo y servicio se dirige una comunicación.

## 3. Rangos de puertos

En TCP y UDP los puertos tienen valores entre 0 y 65535.

Se suelen distinguir:

- **Puertos conocidos:** 0–1023.
- **Puertos registrados:** 1024–49151.
- **Puertos dinámicos o privados:** 49152–65535.

Esta clasificación describe rangos habituales de asignación. La utilización real depende de la aplicación y del sistema.

## 4. Puertos de origen y destino

En una conexión intervienen normalmente:
- IP de origen.
- Puerto de origen.
- IP de destino.
- Puerto de destino.
- Protocolo de transporte.

Ejemplo: un navegador puede utilizar un puerto de origen dinámico para conectarse al puerto TCP 443 de un servidor web.

El puerto de origen puede cambiar entre conexiones. El puerto de destino suele corresponder al servicio al que se quiere acceder.

## 5. TCP: establecimiento de conexión

TCP utiliza un proceso conocido como three-way handshake:

1. El cliente envía SYN.
2. El servidor responde SYN-ACK.
3. El cliente responde ACK.

Tras establecerse la conexión, ambos extremos pueden intercambiar datos siguiendo las reglas de TCP.

Este mecanismo permite sincronizar la comunicación y establecer el estado de la conexión.

## 6. UDP

UDP envía datagramas sin establecer previamente una conexión como TCP.

Ventajas:
- Menor sobrecarga de protocolo.
- Adecuado para consultas breves o aplicaciones sensibles a la latencia.

Limitaciones:
- No garantiza por sí mismo la entrega.
- No garantiza el orden de los datagramas.
- La aplicación puede necesitar mecanismos adicionales.

## 7. Conexiones y estados

Una herramienta de diagnóstico puede mostrar:
- Dirección local.
- Puerto local.
- Dirección remota.
- Puerto remoto.
- Protocolo.
- Estado de la conexión.
- Proceso asociado.

En TCP pueden aparecer estados como LISTENING, ESTABLISHED, TIME_WAIT o CLOSE_WAIT.

Un puerto en escucha indica que un proceso está preparado para recibir conexiones en una dirección y puerto determinados. No significa automáticamente que sea accesible desde Internet: también intervienen el firewall, el enrutamiento y otros controles.

## 8. Herramientas de consulta

En Windows:
- `ipconfig` muestra configuración IP.
- `netstat -ano` muestra conexiones y PID.
- `Get-NetTCPConnection` permite consultar conexiones TCP.
- `Test-NetConnection host -Port puerto` permite probar conectividad TCP a un destino autorizado.

En Linux:
- `ip addr` muestra interfaces y direcciones.
- `ss -tulpen` muestra sockets TCP/UDP en escucha.
- `ss -tan` muestra sockets TCP.
- `ip route` muestra rutas.

No se deben realizar pruebas contra sistemas ajenos sin autorización expresa.

## 9. Ejemplo guiado

Un ordenador navega a una web HTTPS.

La conexión puede representarse así:

- Origen: IP privada del equipo y puerto dinámico.
- Destino: IP del servidor web y TCP 443.
- Protocolo de aplicación: HTTPS.
- Transporte: TCP en el caso tradicional mostrado.

La consulta DNS previa permite resolver el nombre del servidor a una dirección IP, aunque los detalles pueden variar según el entorno y los protocolos utilizados.

## 10. Actividades

### Actividad 1. Interpreta conexiones

Explica qué significan estos ejemplos:

- `10.0.0.15:51522 → 203.0.113.20:443 TCP`
- `10.0.0.15:53000 → 10.0.0.1:53 UDP`
- `10.0.0.15:51523 → 10.0.0.30:22 TCP`

Identifica origen, destino, puertos y posible finalidad.

### Actividad 2. Consulta local

En un equipo de laboratorio, ejecuta las herramientas indicadas para tu sistema operativo y registra cinco conexiones o servicios en escucha.

Para cada resultado explica qué proceso o aplicación podría estar relacionado y si esperabas encontrarlo.

### Actividad 3. Diagnóstico

Un usuario indica que no puede acceder a una aplicación web interna. Explica qué comprobarías en orden: configuración IP, resolución DNS, conectividad, puerto, servicio y firewall.
