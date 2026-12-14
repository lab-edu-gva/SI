---
modulo: MF0486_3
titulo: Servicios, puertos y bastionado de sistemas
tipo: material-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# 4. Servicios, puertos y bastionado de sistemas

## 4.1. Qué es un servicio de red

Un servicio de red es un programa que ofrece una funcionalidad a otros equipos: web, correo, resolución de nombres, transferencia de archivos, acceso remoto o bases de datos.

Para que un servicio pueda recibir comunicaciones debe estar ejecutándose y, normalmente, escuchar en una dirección y puerto. Un puerto es un identificador lógico de transporte; no es una conexión física.

Los protocolos TCP y UDP funcionan en la capa de transporte:
- TCP establece una comunicación orientada a conexión y proporciona mecanismos de entrega ordenada y retransmisión.
- UDP envía datagramas sin establecer una conexión equivalente; tiene menos sobrecarga y se utiliza cuando la aplicación gestiona la fiabilidad o necesita baja latencia.

## 4.2. Direcciones IP, puertos y sockets

La dirección IP identifica una interfaz en una red IP. El puerto identifica el punto de comunicación de una aplicación. La combinación de dirección, protocolo y puerto permite localizar un servicio.

Un socket representa un extremo de comunicación. Un servidor puede escuchar en todas sus interfaces o limitarse a una interfaz concreta. Escuchar en `0.0.0.0` en IPv4 suele significar aceptar conexiones dirigidas a cualquiera de las interfaces IPv4 locales; no significa automáticamente que el servicio sea accesible desde Internet, porque también intervienen rutas, NAT y cortafuegos.

## 4.3. Puertos conocidos

Algunos puertos habituales:

| Puerto | Protocolo habitual | Servicio |
|---:|---|---|
| 20/21 TCP | FTP | Transferencia tradicional de archivos |
| 22 TCP | SSH | Administración remota segura |
| 23 TCP | Telnet | Terminal remota sin cifrado |
| 25 TCP | SMTP | Envío entre servidores de correo |
| 53 TCP/UDP | DNS | Resolución de nombres |
| 80 TCP | HTTP | Web sin cifrado |
| 110 TCP | POP3 | Recepción de correo |
| 143 TCP | IMAP | Acceso a correo |
| 443 TCP | HTTPS | Web cifrada con TLS |
| 445 TCP | SMB | Compartición de archivos Windows |
| 3389 TCP/UDP | RDP | Escritorio remoto Windows |

El puerto no demuestra por sí solo qué aplicación se está ejecutando. Un servicio puede utilizar un puerto no habitual y un atacante puede encontrar servicios en puertos alternativos. Por eso es necesario identificar procesos y validar configuraciones.

## 4.4. Servicios innecesarios y superficie de ataque

Cada servicio activo puede introducir código, dependencias, puertos y configuraciones que necesitan mantenimiento. La superficie de ataque es el conjunto de puntos por los que un sistema puede ser atacado.

Reducirla implica:
- Desinstalar software que no se utiliza.
- Deshabilitar servicios innecesarios.
- Cerrar puertos que no deban estar disponibles.
- Limitar interfaces de escucha.
- Restringir orígenes mediante reglas de red.
- Eliminar cuentas y componentes por defecto.
- Mantener inventario de servicios.

Desactivar un servicio sin analizar dependencias puede interrumpir una función legítima. Primero hay que identificarlo, conocer su finalidad y comprobar qué aplicaciones dependen de él.

## 4.5. Bastionado o hardening

El hardening es el proceso de reducir la exposición de un sistema mediante configuraciones seguras. No existe una receta universal: un servidor web y un equipo de usuario tienen necesidades diferentes.

Medidas habituales:
1. Instalar una versión soportada del sistema operativo.
2. Aplicar actualizaciones de seguridad.
3. Eliminar componentes innecesarios.
4. Configurar cuentas y permisos.
5. Desactivar protocolos inseguros.
6. Restringir servicios y puertos.
7. Configurar cortafuegos local.
8. Habilitar registros y sincronización horaria.
9. Proteger el acceso administrativo.
10. Establecer copias de seguridad y recuperación.
11. Documentar la configuración.
12. Verificar periódicamente que no haya cambios no autorizados.

## 4.6. Actualizaciones y gestión de parches

Las actualizaciones corrigen errores, vulnerabilidades y problemas de estabilidad. No actualizar deja fallos conocidos disponibles para posibles atacantes.

Un proceso controlado debe:
- Identificar sistemas y versiones.
- Consultar avisos del fabricante.
- Valorar criticidad y exposición.
- Probar actualizaciones cuando el entorno lo permita.
- Programar ventanas de mantenimiento.
- Disponer de copia o mecanismo de reversión.
- Instalar y verificar.
- Registrar el resultado.

No todas las actualizaciones tienen la misma prioridad. Una vulnerabilidad explotada activamente en un servicio expuesto requiere atención urgente. Aun así, instalar parches sin pruebas en sistemas críticos puede provocar interrupciones; se necesita equilibrio y procedimiento.

## 4.7. Acceso remoto

El acceso remoto debe protegerse especialmente porque permite administrar sistemas desde otra ubicación. SSH es una opción habitual para sistemas Unix/Linux. RDP se utiliza en entornos Windows, pero debe restringirse y protegerse.

Buenas prácticas:
- Evitar exponer directamente servicios administrativos a Internet cuando exista una alternativa segura.
- Utilizar VPN o pasarela de acceso.
- Exigir MFA cuando sea posible.
- Limitar orígenes y usuarios.
- Deshabilitar cuentas por defecto.
- Mantener registros.
- Utilizar claves o mecanismos robustos.
- Evitar protocolos sin cifrado como Telnet.

Cambiar el puerto por defecto puede reducir ruido automatizado, pero no sustituye autenticación robusta, parcheado ni filtrado.

## 4.8. Configuración segura de SSH

En un servidor Linux, la configuración de SSH suele encontrarse en archivos del servicio, aunque la ruta exacta depende de la distribución. Antes de cambiarla conviene hacer copia, validar sintaxis y mantener una sesión de administración abierta para evitar quedarse fuera.

Medidas habituales: limitar usuarios autorizados, impedir acceso directo de root cuando proceda, utilizar autenticación por clave, desactivar métodos débiles y restringir el acceso mediante firewall. Los cambios deben probarse desde una segunda sesión antes de cerrar la actual.

## 4.9. Servicios web y bases de datos

Un servidor web debe ejecutar únicamente los módulos necesarios, utilizar TLS, mantener actualizado el software y separar los permisos del proceso web de los permisos administrativos.

Las bases de datos no deberían exponerse públicamente si solo necesitan ser utilizadas por la aplicación. Conviene escuchar en interfaces privadas, utilizar cuentas específicas por aplicación, limitar privilegios y proteger copias.

La contraseña de la base de datos no debe estar escrita en repositorios públicos ni en scripts accesibles para cualquier usuario. Los secretos deben almacenarse mediante mecanismos apropiados.

## 4.10. Verificación del bastionado

Una configuración segura debe comprobarse. Algunas comprobaciones posibles:
- Revisar servicios activos.
- Consultar puertos en escucha.
- Revisar reglas del firewall.
- Comprobar cuentas y grupos.
- Verificar actualizaciones.
- Revisar registros.
- Comparar configuración con una línea base aprobada.

Una línea base es una configuración de referencia conocida como aceptable. Las desviaciones deben analizarse: pueden ser cambios legítimos o indicios de una modificación no autorizada.

## Caso guiado

Un servidor Linux ofrece una web corporativa, una base de datos y acceso SSH. La base de datos escucha en todas las interfaces y el acceso SSH permite iniciar sesión con contraseña desde cualquier origen.

Propón un plan de bastionado. Explica qué revisarías antes de cambiar nada, qué servicios deberían ser accesibles desde cada red y cómo verificarías que no has interrumpido la web.

## Resumen

Los servicios ofrecen funciones, los puertos identifican puntos de comunicación y el hardening reduce la superficie de ataque. La seguridad requiere inventario, actualizaciones, mínimo privilegio, acceso remoto controlado y verificación.

## Autoevaluación

1. ¿Qué diferencia existe entre dirección IP y puerto?
2. ¿Qué aporta TCP frente a UDP?
3. ¿Por qué un puerto abierto no identifica de forma concluyente una aplicación?
4. ¿Qué es la superficie de ataque?
5. ¿Qué significa hardening?
6. ¿Por qué no debe deshabilitarse un servicio sin analizar dependencias?
7. ¿Qué fases debería incluir la gestión de parches?
8. ¿Por qué conviene evitar exponer una base de datos a Internet?
9. ¿Qué limitación tiene cambiar el puerto por defecto de SSH?
10. ¿Qué es una línea base de configuración?
