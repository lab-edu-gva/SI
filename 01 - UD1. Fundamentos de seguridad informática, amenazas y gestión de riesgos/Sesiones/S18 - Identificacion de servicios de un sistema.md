# S18 – Identificación de servicios de un sistema

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque:** Identificación de servicios y exposición de sistemas  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Comprender qué es un servicio informático.
- Diferenciar proceso, servicio y puerto.
- Identificar servicios habituales en servidores.
- Reconocer por qué los servicios innecesarios aumentan la superficie de ataque.
- Conocer herramientas básicas para consultar servicios en un equipo propio o autorizado.

## 2. ¿Qué es un servicio?

Un servicio es una función que un sistema ofrece a otros programas, usuarios o equipos.

Ejemplos:
- Servicio web.
- Servicio de resolución de nombres DNS.
- Servicio de correo.
- Servicio de archivos.
- Servicio de acceso remoto.
- Servicio de bases de datos.
- Servicio de impresión.

Un servicio suele estar asociado a uno o varios procesos que se ejecutan en el sistema. Dependiendo de su función, puede aceptar conexiones de red o trabajar únicamente de forma local.

## 3. Proceso, servicio y puerto

No son sinónimos:

- **Proceso:** programa que está ejecutándose.
- **Servicio:** función ofrecida por el sistema o aplicación.
- **Puerto:** número lógico que identifica un punto de comunicación en los protocolos de transporte TCP o UDP.

Un proceso puede ofrecer varios servicios y utilizar diferentes puertos. También puede haber servicios que no escuchen en la red.

## 4. Servicios habituales

| Servicio | Función | Puerto habitual |
|---|---|---:|
| HTTP | Acceso web sin cifrado de transporte | TCP 80 |
| HTTPS | Acceso web protegido mediante TLS | TCP 443 |
| SSH | Administración remota segura | TCP 22 |
| DNS | Resolución de nombres | UDP/TCP 53 |
| SMTP | Envío de correo entre servidores o clientes, según configuración | TCP 25 |
| IMAP | Acceso y sincronización de correo | TCP 143 |
| IMAPS | IMAP protegido mediante TLS | TCP 993 |
| RDP | Escritorio remoto de Windows | TCP/UDP 3389 |
| SMB | Compartición de archivos e impresoras | TCP 445 |
| DHCP | Asignación dinámica de configuración IP | UDP 67/68 |
| PostgreSQL | Base de datos PostgreSQL | TCP 5432 |

Los puertos son valores habituales, no garantías. Un servicio puede configurarse para utilizar otro puerto.

## 5. TCP y UDP

### TCP

Protocolo orientado a conexión. Establece una comunicación y proporciona mecanismos de entrega ordenada y control de errores.

Se utiliza, por ejemplo, en HTTP/HTTPS, SSH y muchas conexiones de bases de datos.

### UDP

Protocolo sin establecimiento de conexión. Tiene menos mecanismos de control integrados y se utiliza cuando interesa reducir latencia o cuando la aplicación gestiona sus propios mecanismos.

Se utiliza, por ejemplo, en consultas DNS y DHCP.

Algunos servicios pueden utilizar TCP y UDP según la operación o implementación.

## 6. Superficie de ataque

La superficie de ataque está formada por los puntos por los que un sistema podría ser atacado.

Cada servicio expuesto puede introducir:
- Vulnerabilidades del software.
- Errores de configuración.
- Credenciales débiles.
- Funciones innecesarias.
- Riesgos derivados de versiones sin soporte.

Reducir la superficie de ataque implica desactivar servicios que no se necesitan, limitar quién puede acceder y mantener actualizados los componentes que sí deben estar disponibles.

## 7. Identificación de servicios en sistemas propios

En Windows se pueden consultar servicios desde:
- Administrador de tareas.
- Consola `services.msc`.
- PowerShell: `Get-Service`.
- PowerShell: `Get-NetTCPConnection` para consultar conexiones TCP.

En Linux se pueden consultar servicios con:
- `systemctl --type=service`
- `systemctl status nombre-servicio`
- `ss -tulpen` para observar sockets en escucha y procesos asociados cuando se dispone de permisos.

Estas herramientas deben utilizarse sobre equipos propios o sistemas para los que exista autorización.

## 8. Ejemplo guiado

Un servidor de una empresa necesita ofrecer:
- Una página web pública.
- Acceso SSH únicamente desde la red de administración.
- Una base de datos utilizada por la aplicación web.

No necesita compartir archivos mediante SMB con Internet ni ofrecer escritorio remoto públicamente.

La revisión debe determinar qué servicios están activos, cuáles son necesarios y desde qué redes deben poder alcanzarse.

## 9. Actividades

### Actividad 1. Relaciona servicio y función

Relaciona HTTP, HTTPS, SSH, DNS, SMTP, RDP y SMB con su función. Indica qué riesgos existirían si se expusieran sin restricciones a Internet.

### Actividad 2. Inventario de servicios

En un equipo de laboratorio propio o autorizado, consulta los servicios activos utilizando las herramientas del sistema operativo.

Registra:
- Nombre del servicio.
- Estado.
- Función conocida.
- Si necesita acceso de red.
- Si es necesario para el equipo.

No detengas ni deshabilites servicios sin autorización del docente.

### Actividad 3. Decisión de seguridad

Un servidor tiene activos HTTP, HTTPS, SSH, SMB y RDP. La empresa solo necesita una web pública y administración remota desde una red interna.

Indica qué servicios conservarías, cuáles limitarías y qué preguntas realizarías antes de deshabilitar alguno.
