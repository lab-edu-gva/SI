---
modulo: MF0486_3
titulo: Cortafuegos y filtrado de tráfico
tipo: material-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# 5. Cortafuegos y filtrado de tráfico

## 5.1. Función de un cortafuegos

Un cortafuegos o firewall controla el tráfico de red según un conjunto de reglas. Puede permitir, bloquear o registrar comunicaciones en función de criterios como dirección de origen, destino, protocolo, puerto, interfaz o estado de la conexión.

No es un antivirus ni garantiza que todo el tráfico permitido sea seguro. Si se permite HTTPS hacia un servidor vulnerable, el cortafuegos no corrige la vulnerabilidad de la aplicación. Su función es controlar comunicaciones, no sustituir el resto de medidas.

## 5.2. Tipos de cortafuegos

- Firewall de host: se ejecuta en un equipo y protege ese sistema.
- Firewall de red: controla tráfico entre redes.
- Firewall perimetral: se coloca en el límite entre la red corporativa y redes externas.
- Firewall de nueva generación: puede incorporar inspección de aplicaciones, usuarios, reputación y otras capacidades.
- Firewall de aplicaciones web (WAF): analiza peticiones HTTP/HTTPS para proteger aplicaciones web frente a determinados ataques.

Un WAF no sustituye la programación segura y un firewall de red no sustituye la segmentación ni el control de identidad.

## 5.3. Filtrado por paquetes

El filtrado básico evalúa campos de los paquetes: IP origen, IP destino, protocolo y puertos. Una regla puede permitir que los equipos de una subred accedan al servidor web por TCP 443 y bloquear el resto.

El orden de las reglas importa en muchos sistemas. Una regla general colocada antes que una regla específica puede impedir que esta última llegue a evaluarse.

## 5.4. Políticas por defecto

Dos enfoques habituales:

- Permitir todo salvo lo expresamente bloqueado.
- Bloquear todo salvo lo expresamente permitido.

El segundo enfoque, conocido como denegación por defecto, suele ofrecer una postura más restrictiva. Requiere documentar qué comunicaciones son necesarias y probar las reglas para evitar interrupciones.

Ejemplo: si un servidor solo necesita recibir HTTPS desde Internet y administrar SSH desde una red de gestión, no debería aceptar conexiones entrantes desde cualquier origen a todos sus puertos.

## 5.5. Firewall con estado y sin estado

Un firewall sin estado evalúa cada paquete de forma independiente. Un firewall con estado mantiene información sobre conexiones y puede reconocer si un paquete pertenece a una comunicación ya establecida.

El seguimiento de estado facilita permitir respuestas a conexiones iniciadas desde dentro sin abrir indiscriminadamente conexiones nuevas desde fuera. Aun así, las reglas deben diseñarse con cuidado y comprobarse en ambos sentidos.

## 5.6. Entrada, salida y tráfico entre redes

Las reglas de entrada controlan comunicaciones dirigidas al equipo o red protegida. Las reglas de salida controlan comunicaciones que se originan desde ella. El tráfico entre segmentos internos también debe controlarse.

Limitar únicamente las conexiones entrantes deja sin controlar posibles comunicaciones salientes de malware o de aplicaciones comprometidas. La política debe responder a las necesidades reales del servicio.

## 5.7. NAT y firewall

NAT traduce direcciones IP y, en algunas modalidades, puertos. Se utiliza habitualmente para conectar redes privadas con Internet. NAT no debe confundirse con un cortafuegos: aunque ciertas traducciones dificulten conexiones entrantes no solicitadas, la seguridad depende de las reglas y del comportamiento del dispositivo.

El reenvío de puertos publica un servicio interno a través de una dirección externa. Debe hacerse solo cuando exista una necesidad y aplicando controles adicionales.

## 5.8. Diseño de reglas

Una regla debe tener finalidad clara, responsable, origen, destino, protocolo, puerto, acción y justificación. También conviene indicar fecha de alta, fecha de revisión y sistemas afectados.

Ejemplo conceptual:

| Origen | Destino | Protocolo/puerto | Acción | Motivo |
|---|---|---|---|---|
| Internet | Web pública | TCP 443 | Permitir | Servicio HTTPS |
| Red de gestión | Servidor | TCP 22 | Permitir | Administración SSH |
| Red invitados | Red servidores | Cualquiera | Denegar | Aislamiento |
| Servidor web | Base de datos | TCP 5432 | Permitir | Conexión de aplicación |

La regla de base de datos debe limitarse al servidor web, no a toda la red si no es necesario.

## 5.9. Errores habituales

- Crear reglas demasiado amplias.
- Permitir cualquier origen por comodidad.
- Olvidar el tráfico de salida.
- Mantener reglas antiguas sin propietario.
- Duplicar reglas y no saber cuál se aplica.
- Publicar servicios administrativos directamente.
- No registrar bloqueos relevantes.
- No documentar excepciones.
- No probar antes de aplicar cambios.

Las reglas deben revisarse periódicamente y eliminarse cuando el servicio deje de existir.

## 5.10. Diagnóstico de conectividad

Cuando una conexión falla hay que determinar dónde se produce el bloqueo. Un método ordenado:

1. Comprobar que el equipo tiene dirección IP y puerta de enlace.
2. Verificar resolución DNS.
3. Comprobar que el servicio está activo.
4. Confirmar que escucha en la interfaz y puerto esperados.
5. Revisar firewall local.
6. Revisar firewall de red y reglas NAT.
7. Comprobar rutas y segmentación.
8. Revisar registros.

No conviene desactivar todos los cortafuegos como primera prueba. Puede ocultar el problema y dejar el equipo expuesto.

## 5.11. Registros y mantenimiento

Los registros ayudan a identificar conexiones permitidas o bloqueadas, intentos repetidos y cambios de configuración. Deben incluir información suficiente para investigar sin generar un volumen imposible de revisar.

Las reglas deben someterse a revisión: confirmar que siguen siendo necesarias, que el origen y destino son correctos y que no existe una alternativa más restrictiva.

## Caso guiado

Una empresa tiene tres redes: administración, servidores e invitados. Los invitados necesitan Internet, pero no deben acceder a impresoras ni servidores internos. El personal de administración necesita acceder a una aplicación alojada en servidores y el equipo técnico necesita administrar los servidores.

Diseña una tabla de reglas. Aplica denegación por defecto y justifica cada excepción.

## Resumen

El firewall controla comunicaciones mediante reglas. La denegación por defecto, el filtrado de entrada y salida, el seguimiento de estado y la revisión periódica reducen la exposición. NAT y firewall son conceptos diferentes.

## Autoevaluación

1. ¿Qué función cumple un firewall?
2. ¿Por qué no sustituye a un antivirus?
3. ¿Qué significa denegación por defecto?
4. ¿Qué diferencia existe entre firewall con estado y sin estado?
5. ¿Por qué deben controlarse también las conexiones salientes?
6. ¿Qué diferencia hay entre NAT y filtrado?
7. ¿Qué campos debería documentar una regla?
8. ¿Por qué una regla demasiado amplia es peligrosa?
9. ¿Qué pasos seguirías para diagnosticar un puerto inaccesible?
10. ¿Por qué deben revisarse las reglas antiguas?
