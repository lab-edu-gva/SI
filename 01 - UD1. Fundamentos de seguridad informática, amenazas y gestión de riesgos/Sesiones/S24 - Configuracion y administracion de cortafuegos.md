# S24 – Configuración y administración de cortafuegos

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque:** Cortafuegos y control del tráfico de red  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Comprender el proceso de diseño de reglas.
- Diferenciar tráfico entrante y saliente.
- Aplicar el principio de mínimo acceso.
- Reconocer la importancia del orden y la documentación de reglas.
- Conocer herramientas de firewall de Windows y Linux.

## 2. Tráfico entrante y saliente

- **Entrante:** comunicación que llega al equipo o red protegida.
- **Saliente:** comunicación que se origina desde el equipo o red protegida.

Una política puede controlar ambos sentidos. Por ejemplo, un servidor web necesita aceptar conexiones HTTPS entrantes, pero no debería tener libertad ilimitada para iniciar conexiones hacia cualquier destino si su función no lo requiere.

## 3. Diseño de una regla

Antes de crear una regla hay que responder:

1. ¿Quién necesita comunicarse?
2. ¿Con qué equipo o servicio?
3. ¿Qué protocolo y puerto necesita?
4. ¿Desde qué red o dirección?
5. ¿Durante cuánto tiempo?
6. ¿Quién es el responsable?
7. ¿Cómo se comprobará que funciona?

Una regla debe ser lo más específica posible.

## 4. Orden y revisión

En algunos productos, las reglas se procesan secuencialmente. Una regla general colocada antes que otra específica puede impedir que esta última tenga efecto.

Buenas prácticas:
- Documentar el propósito.
- Nombrar las reglas de forma clara.
- Evitar duplicados.
- Revisar reglas temporales.
- Retirar permisos que ya no se necesitan.
- Probar cambios antes de aplicarlos en producción.
- Disponer de una vía de recuperación si se pierde el acceso remoto.

## 5. Firewall de Windows

Windows incorpora Microsoft Defender Firewall.

Puede administrarse mediante:
- Seguridad de Windows.
- Firewall de Windows Defender con seguridad avanzada.
- PowerShell.

Comandos de consulta habituales:
- `Get-NetFirewallProfile`
- `Get-NetFirewallRule`

La creación y modificación de reglas requiere permisos adecuados. En un laboratorio, se debe consultar primero la configuración existente y no deshabilitar el firewall para resolver problemas de conectividad.

## 6. Firewall en Linux

Linux puede utilizar diferentes herramientas según la distribución:

- `nftables`: infraestructura moderna de filtrado de paquetes del kernel.
- `ufw`: interfaz simplificada disponible en diversas distribuciones.
- `firewalld`: gestor dinámico utilizado en varias distribuciones.

Antes de modificar reglas hay que identificar qué herramienta administra realmente el firewall. No conviene mezclar gestores sin comprender cómo interactúan.

Comandos de consulta, según la herramienta instalada:
- `sudo ufw status verbose`
- `sudo nft list ruleset`
- `sudo firewall-cmd --list-all`

No ejecutes comandos de modificación en un equipo de producción o remoto sin autorización, copia de la configuración y procedimiento de recuperación.

## 7. NAT y firewall

NAT (Network Address Translation) modifica direcciones IP y, en algunos casos, puertos durante el tránsito de tráfico.

Se utiliza habitualmente para permitir que varios equipos con direcciones privadas compartan una dirección pública.

NAT no debe confundirse con un firewall. Aunque determinadas configuraciones de NAT dificulten conexiones entrantes no solicitadas, el control de seguridad debe definirse mediante reglas explícitas de filtrado.

## 8. Pruebas y validación

Después de configurar una regla:
1. Comprobar que la regla está activa.
2. Probar el acceso permitido desde el origen previsto.
3. Probar que el acceso no autorizado se bloquea.
4. Revisar registros.
5. Comprobar que otros servicios siguen funcionando.
6. Documentar el resultado.

Una prueba desde un único equipo no demuestra que toda la política sea correcta.

## 9. Ejemplo guiado

Una empresa quiere que:
- Los usuarios accedan a la web corporativa por HTTPS.
- Los administradores accedan por SSH desde una red de gestión.
- Los invitados no accedan a servidores internos.

La administración debe crear reglas concretas para esos flujos, comprobar su efecto y documentar los motivos. No debe abrir toda la red para solucionar un problema puntual.

## 10. Actividades

### Actividad 1. Define reglas

Completa una tabla para una red con:
- Web pública.
- Servidor de aplicaciones.
- Base de datos.
- Red de administración.
- Red de invitados.

Incluye al menos siete reglas con origen, destino, protocolo/puerto, acción y justificación.

### Actividad 2. Plan de cambio

Redacta un procedimiento para modificar una regla de firewall en un servidor remoto sin perder el acceso administrativo. Incluye preparación, copia, prueba, aplicación y recuperación.

### Actividad 3. Diagnóstico

Un usuario no puede acceder a una aplicación interna después de un cambio de firewall.

Describe un proceso de diagnóstico que compruebe:
- Dirección IP y ruta.
- Servicio y puerto.
- Reglas de entrada y salida.
- Registros del firewall.
- Cambios recientes.
- Diferencia entre tráfico permitido y bloqueado.
