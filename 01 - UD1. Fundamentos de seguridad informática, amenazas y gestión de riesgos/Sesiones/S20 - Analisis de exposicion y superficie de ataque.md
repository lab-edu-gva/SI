# S20 – Análisis de exposición y superficie de ataque

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque:** Identificación de servicios y exposición de sistemas  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Comprender qué significa que un servicio esté expuesto.
- Diferenciar un servicio local, interno y público.
- Identificar superficies de ataque en una infraestructura.
- Interpretar resultados básicos de inventario y conectividad.
- Proponer medidas para reducir la exposición.

## 2. ¿Qué significa exposición?

Un servicio está expuesto cuando puede ser alcanzado desde una determinada red o conjunto de equipos.

La exposición puede ser:
- **Local:** accesible únicamente desde el propio equipo.
- **Interna:** accesible desde una red corporativa o segmento determinado.
- **Pública:** accesible desde Internet.

Un servicio público no es necesariamente inseguro. Puede ser necesario, por ejemplo, un servidor web. El objetivo es que solo se expongan los servicios necesarios y con controles adecuados.

## 3. Superficie de ataque

Incluye todos los puntos que podrían utilizarse para comprometer un sistema:

- Servicios de red.
- Aplicaciones web.
- Interfaces administrativas.
- Cuentas de usuario.
- Accesos remotos.
- Dispositivos conectados.
- APIs.
- Proveedores y conexiones externas.
- Configuraciones y componentes desactualizados.

La superficie puede crecer cuando se instalan aplicaciones, se habilitan servicios o se incorporan dispositivos sin revisar sus necesidades de seguridad.

## 4. Inventario y clasificación de exposición

Para cada servicio conviene registrar:

| Campo | Descripción |
|---|---|
| Servicio | Función ofrecida |
| Equipo | Sistema donde se ejecuta |
| Protocolo y puerto | Punto de comunicación |
| Interfaz | Dirección donde escucha |
| Origen permitido | Redes o equipos autorizados |
| Responsable | Persona o equipo encargado |
| Necesidad | Motivo por el que debe estar activo |
| Riesgos | Vulnerabilidades o exposición relevante |

La dirección de escucha importa. Un servicio que escucha solo en `127.0.0.1` normalmente acepta conexiones locales, mientras que uno asociado a una interfaz de red puede aceptar conexiones desde otros equipos, sujeto a las reglas de red.

## 5. Exposición no equivale a vulnerabilidad

Son conceptos diferentes:

- **Exposición:** posibilidad de alcanzar un servicio.
- **Vulnerabilidad:** debilidad que puede ser aprovechada.
- **Amenaza:** circunstancia o agente capaz de causar daño.
- **Riesgo:** posibilidad de que un escenario provoque consecuencias negativas.

Un servicio actualizado y correctamente configurado puede estar expuesto de forma controlada. Un servicio vulnerable puede ser peligroso incluso dentro de una red interna.

## 6. Principales medidas para reducir exposición

- Deshabilitar servicios innecesarios.
- Limitar direcciones de origen.
- Restringir interfaces de escucha.
- Utilizar VPN o pasarelas seguras para administración remota.
- Aplicar autenticación robusta.
- Mantener software actualizado.
- Segmentar redes.
- Utilizar reglas de firewall restrictivas.
- Revisar periódicamente inventarios.
- Monitorizar accesos y eventos.

Cambiar el puerto predeterminado no sustituye a la autenticación, las actualizaciones ni al filtrado de red.

## 7. Herramientas y límites de uso

Las herramientas del sistema permiten revisar servicios locales y conexiones. Las herramientas de exploración de red pueden identificar puertos accesibles, pero deben utilizarse exclusivamente en laboratorios propios o con autorización explícita.

Una comprobación de conectividad indica si un destino responde a una prueba concreta; no demuestra que el servicio sea seguro ni que no existan vulnerabilidades.

## 8. Ejemplo guiado

Una empresa publica un servidor con:
- HTTPS para clientes.
- SSH para administración.
- Una base de datos.
- Un panel de administración.

El análisis detecta que SSH y el panel administrativo son accesibles desde cualquier dirección de Internet, y que la base de datos acepta conexiones desde toda la red.

Propuesta:
- Mantener HTTPS público.
- Restringir SSH a una red o pasarela de administración.
- Limitar la base de datos a la aplicación que la necesita.
- Proteger el panel mediante acceso restringido y MFA.
- Revisar registros y actualizaciones.

## 9. Actividades

### Actividad 1. Clasifica exposición

Clasifica cada servicio como local, interno o público según el escenario:

1. Una base de datos que solo acepta conexiones desde el propio servidor.
2. Una aplicación de intranet accesible desde la red corporativa.
3. Una web de comercio electrónico accesible desde Internet.
4. Un panel administrativo accesible únicamente mediante VPN.

### Actividad 2. Revisión de arquitectura

Una empresa tiene:
- Web pública.
- Base de datos.
- Servicio SSH.
- Escritorio remoto.
- Impresoras de red.
- Wi-Fi de invitados.

Indica qué servicios deberían ser públicos, internos o restringidos a administración. Justifica cada decisión.

### Actividad 3. Plan de reducción

Propón cinco acciones para reducir la superficie de ataque de la empresa del apartado anterior. Ordena las acciones por prioridad y explica cómo comprobarías su eficacia.
