# S23 – Fundamentos de cortafuegos

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque:** Cortafuegos y control del tráfico de red  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Explicar qué es un cortafuegos.
- Comprender su función dentro de una arquitectura de seguridad.
- Diferenciar filtrado por paquetes, estado y aplicación.
- Interpretar reglas básicas de tráfico.
- Reconocer las limitaciones de un firewall.

## 2. ¿Qué es un cortafuegos?

Un cortafuegos o firewall es un sistema que controla el tráfico de red según un conjunto de reglas.

Puede permitir, bloquear o registrar comunicaciones en función de criterios como:
- Dirección IP de origen.
- Dirección IP de destino.
- Protocolo.
- Puerto de origen o destino.
- Interfaz de red.
- Estado de la conexión.
- Aplicación o contenido, en soluciones más avanzadas.

Su objetivo es reducir comunicaciones no autorizadas y controlar qué sistemas pueden comunicarse entre sí.

## 3. Tipos de cortafuegos

### 3.1. Filtrado de paquetes

Analiza información básica de los paquetes, como direcciones, protocolo y puertos.

### 3.2. Cortafuegos con estado (stateful)

Mantiene información sobre el estado de las conexiones y puede permitir el tráfico de respuesta asociado a una conexión previamente autorizada.

### 3.3. Cortafuegos de aplicación o proxy

Intermedia comunicaciones a nivel de aplicación y puede aplicar controles específicos sobre el protocolo.

### 3.4. Firewall de nueva generación

Puede incorporar funciones adicionales como inspección profunda, identificación de aplicaciones, prevención de intrusiones o integración con inteligencia de amenazas. Sus capacidades dependen del producto.

## 4. Firewall de red y firewall de host

- **Firewall de red:** protege o separa segmentos de red y controla el tráfico que pasa por él.
- **Firewall de host:** se ejecuta en un equipo y controla el tráfico que entra o sale de ese sistema.

Ambos pueden complementarse. El firewall de red no sustituye necesariamente al firewall local.

## 5. Política de reglas

Una política de seguridad define qué tráfico se permite y cuál se bloquea.

Principios habituales:

- Denegar por defecto el tráfico que no se necesita.
- Permitir únicamente comunicaciones justificadas.
- Restringir los orígenes.
- Documentar cada regla.
- Eliminar reglas obsoletas.
- Registrar eventos relevantes.
- Revisar periódicamente la configuración.

Una regla demasiado amplia puede permitir más comunicaciones de las necesarias.

## 6. Interpretación de reglas

Ejemplo conceptual:

| Origen | Destino | Protocolo/puerto | Acción |
|---|---|---|---|
| Internet | Servidor web | TCP 443 | Permitir |
| Internet | Servidor SSH | TCP 22 | Denegar |
| Red administración | Servidor SSH | TCP 22 | Permitir |
| Red invitados | Red servidores | Cualquiera | Denegar |

El orden de evaluación de reglas depende del producto y de su configuración. En muchos firewalls, el orden importa.

## 7. Limitaciones

Un firewall no:
- Evita todos los ataques de phishing.
- Corrige vulnerabilidades de las aplicaciones.
- Sustituye a las actualizaciones.
- Garantiza que un equipo interno esté libre de malware.
- Protege automáticamente los datos copiados a un USB.
- Sustituye a las copias de seguridad.

Debe formar parte de una estrategia de defensa en profundidad.

## 8. Ejemplo guiado

Una empresa tiene una web pública y una red interna.

Necesita:
- Permitir HTTPS desde Internet al servidor web.
- Permitir SSH únicamente desde la red de administración.
- Permitir que el servidor web consulte la base de datos.
- Impedir que la red de invitados acceda a servidores internos.

Las reglas deben ser específicas y limitar origen, destino y servicio. No sería adecuado permitir todo el tráfico entre Internet y la red interna.

## 9. Actividades

### Actividad 1. Interpreta reglas

Explica qué permite o bloquea cada regla del apartado 6. Identifica cuál protege el acceso administrativo y cuál separa la red de invitados.

### Actividad 2. Diseña reglas

Una empresa dispone de:
- Web pública.
- Servidor de base de datos.
- Red de empleados.
- Red de invitados.
- Red de administración.

Diseña una tabla de al menos seis reglas indicando origen, destino, servicio y acción.

### Actividad 3. Detecta errores

Explica los riesgos de estas decisiones:
- Permitir cualquier puerto desde Internet a la red interna.
- Permitir SSH desde cualquier dirección.
- No revisar reglas antiguas.
- Confiar exclusivamente en el firewall para proteger los servidores.
