# S21 – Fortalecimiento de sistemas: hardening

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque:** Robustecimiento y configuración segura  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Definir el concepto de hardening.
- Identificar configuraciones inseguras habituales.
- Conocer medidas de fortalecimiento en sistemas operativos.
- Comprender la importancia de reducir servicios y privilegios.
- Elaborar una lista básica de comprobación de seguridad.

## 2. ¿Qué es el hardening?

El hardening o fortalecimiento consiste en reducir la superficie de ataque y configurar un sistema para que sea más resistente frente a amenazas.

No consiste en instalar una única herramienta. Es un conjunto de decisiones sobre configuración, servicios, cuentas, actualizaciones, permisos, registros y mantenimiento.

El objetivo es mantener únicamente los componentes necesarios y protegerlos de forma adecuada.

## 3. Principios del hardening

- Instalar solo lo necesario.
- Deshabilitar servicios que no se utilizan.
- Aplicar actualizaciones de seguridad.
- Eliminar cuentas y credenciales predeterminadas.
- Utilizar cuentas estándar para tareas cotidianas.
- Aplicar mínimo privilegio.
- Configurar el firewall.
- Proteger los datos mediante cifrado.
- Activar registros relevantes.
- Realizar copias de seguridad.
- Revisar la configuración periódicamente.

## 4. Fortalecimiento de Windows

Medidas habituales:
- Mantener Windows y aplicaciones actualizados.
- Utilizar Microsoft Defender u otra solución de protección gestionada.
- Activar el firewall de Windows.
- Deshabilitar protocolos y servicios innecesarios.
- Evitar cuentas compartidas.
- Limitar administradores locales.
- Configurar bloqueo de pantalla.
- Activar cifrado de dispositivo o BitLocker cuando esté disponible y sea apropiado.
- Revisar políticas de contraseñas y autenticación.
- Habilitar auditoría de eventos relevantes.

Las opciones concretas dependen de la edición, versión y administración del equipo.

## 5. Fortalecimiento de Linux

Medidas habituales:
- Mantener paquetes y kernel actualizados.
- Instalar solo paquetes necesarios.
- Gestionar privilegios mediante cuentas administrativas controladas y `sudo`.
- Deshabilitar servicios no utilizados.
- Configurar SSH de forma segura.
- Utilizar firewall local.
- Aplicar permisos correctos a archivos y directorios.
- Revisar cuentas, grupos y tareas programadas.
- Activar registros y monitorización.
- Proteger claves privadas y secretos.

No se deben copiar configuraciones de seguridad sin comprender su efecto. Una modificación incorrecta puede dejar el sistema inaccesible.

## 6. Configuraciones predeterminadas

Las instalaciones nuevas pueden incluir servicios, cuentas o reglas que no son necesarios para una función concreta.

La organización debe:
1. Identificar la configuración inicial.
2. Compararla con las necesidades del sistema.
3. Eliminar o restringir lo innecesario.
4. Documentar los cambios.
5. Probar que la función prevista sigue operativa.

## 7. Referencias de configuración segura

Para establecer una línea base de seguridad pueden consultarse:
- Guías CCN-STIC del Centro Criptológico Nacional, según el sistema y el entorno.
- Recomendaciones de seguridad del fabricante.
- CIS Benchmarks, cuando resulten aplicables.
- Normas y políticas internas.

Una línea base es una configuración de referencia que permite mantener los equipos de forma homogénea y revisar desviaciones.

## 8. Ejemplo guiado

Un servidor Linux recién instalado tiene:
- Servicios que no necesita.
- Acceso SSH permitido desde cualquier red.
- Paquetes pendientes de actualizar.
- Una cuenta administrativa utilizada para todas las tareas.
- Firewall sin reglas específicas.

Plan inicial:
1. Identificar los servicios necesarios.
2. Actualizar el sistema siguiendo un procedimiento controlado.
3. Restringir el acceso SSH.
4. Utilizar cuentas individuales y privilegios controlados.
5. Definir reglas de firewall.
6. Revisar registros.
7. Documentar y probar los cambios.

## 9. Actividades

### Actividad 1. Detecta debilidades

Identifica al menos seis problemas de seguridad en el ejemplo guiado y explica qué riesgo genera cada uno.

### Actividad 2. Lista de hardening

Elabora una lista de comprobación de diez controles para fortalecer un equipo Windows o Linux. Clasifícalos por cuentas, actualizaciones, servicios, red, datos y registros.

### Actividad 3. Plan de cambios

Selecciona cinco medidas de tu lista y crea un plan de implantación que incluya orden, responsable, posible impacto en el servicio y forma de verificar el resultado.
