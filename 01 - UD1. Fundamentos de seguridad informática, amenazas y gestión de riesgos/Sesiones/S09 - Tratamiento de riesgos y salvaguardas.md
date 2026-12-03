# S09 – Tratamiento de riesgos y salvaguardas

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Unidad:** Fundamentos de seguridad informática y gestión de riesgos  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Comprender qué significa tratar un riesgo.
- Diferenciar medidas preventivas, detectivas y correctivas.
- Conocer salvaguardas técnicas, organizativas y físicas.
- Relacionar controles con amenazas y vulnerabilidades.
- Comprender la importancia de comprobar la eficacia de las medidas.

## 2. ¿Qué es una salvaguarda?

Una salvaguarda o control de seguridad es una medida destinada a proteger activos y reducir los riesgos.

Puede actuar sobre:

- La probabilidad de que ocurra un incidente.
- El impacto que tendría el incidente.
- La capacidad de detectar el incidente.
- La capacidad de recuperar la actividad.

Ejemplo: una copia de seguridad no impide que se produzca un ransomware, pero puede reducir sus consecuencias si la copia está aislada, protegida y se puede restaurar.

## 3. Tipos de controles según su función

### 3.1. Preventivos

Intentan evitar que ocurra un incidente.

Ejemplos:

- Autenticación multifactor.
- Actualizaciones de seguridad.
- Control de acceso.
- Formación frente al phishing.
- Configuración segura de equipos.
- Cortafuegos correctamente configurados.

### 3.2. Detectivos

Permiten descubrir actividades sospechosas o incidentes.

Ejemplos:

- Registros de eventos.
- Sistemas de detección de intrusiones.
- Alertas de inicio de sesión.
- Monitorización de red.
- Revisiones de cuentas y permisos.

### 3.3. Correctivos y de recuperación

Permiten corregir daños o recuperar la actividad.

Ejemplos:

- Restauración de copias de seguridad.
- Reinstalación de equipos.
- Aplicación de parches correctivos.
- Procedimientos de respuesta a incidentes.
- Recuperación ante desastres.

Un mismo control puede cumplir varias funciones según cómo se utilice.

## 4. Controles técnicos, organizativos y físicos

### 4.1. Técnicos

Se aplican mediante hardware, software o configuración tecnológica.

- Cortafuegos.
- Antivirus o herramientas EDR.
- Cifrado de discos.
- Autenticación multifactor.
- Segmentación de redes.
- Copias de seguridad.
- Gestión de actualizaciones.

### 4.2. Organizativos

Establecen normas, responsabilidades y procedimientos.

- Política de contraseñas.
- Política de uso aceptable.
- Procedimiento de altas y bajas de usuarios.
- Formación del personal.
- Clasificación de la información.
- Plan de respuesta a incidentes.
- Revisión periódica de permisos.

### 4.3. Físicos

Protegen instalaciones y equipos.

- Cerraduras y control de acceso.
- Cámaras de vigilancia, cuando proceda.
- Protección frente a incendios.
- Sistemas de alimentación ininterrumpida (SAI).
- Control de temperatura.
- Armarios y salas técnicas cerradas.

La seguridad física y la lógica deben complementarse.

## 5. Selección de medidas

No se deben instalar controles de forma indiscriminada. Para elegirlos hay que considerar:

1. Qué riesgo se quiere tratar.
2. Qué activo está afectado.
3. Qué vulnerabilidad se pretende corregir.
4. Cuánto reduce el control la probabilidad o el impacto.
5. Coste de adquisición y mantenimiento.
6. Facilidad de uso y efectos sobre el trabajo.
7. Requisitos legales y contractuales.
8. Cómo se comprobará su eficacia.

Una medida muy costosa puede no ser adecuada si el riesgo que reduce es pequeño. Por otro lado, un control barato puede ser prioritario si protege información crítica.

## 6. Defensa en profundidad

La defensa en profundidad consiste en utilizar varias capas de protección, de manera que el fallo de una medida no deje el sistema completamente expuesto.

Ejemplo para proteger una cuenta corporativa:

- Contraseña robusta.
- Autenticación multifactor.
- Acceso condicionado por dispositivos o ubicación cuando sea apropiado.
- Alertas ante accesos anómalos.
- Registro de actividad.
- Procedimiento para bloquear cuentas comprometidas.

Ninguna medida aislada es infalible. Las capas reducen la dependencia de un único control.

## 7. Ejemplo guiado

Una empresa detecta riesgo de ransomware en sus equipos.

| Problema | Medida | Tipo |
|---|---|---|
| Sistemas desactualizados | Gestión de parches | Preventiva / técnica |
| Usuarios abren adjuntos maliciosos | Formación y filtrado de correo | Preventiva |
| Actividad sospechosa no detectada | Monitorización y alertas | Detectiva |
| Copias conectadas permanentemente | Copias aisladas y protegidas | Recuperación |
| No existe protocolo de actuación | Plan de respuesta | Organizativa |

La empresa debe comprobar periódicamente que las actualizaciones se instalan, que las alertas funcionan y que las copias pueden restaurarse.

## 8. Seguimiento y revisión

Después de implantar una medida hay que verificar:

- Si está correctamente configurada.
- Si se utiliza.
- Si reduce el riesgo esperado.
- Si genera problemas operativos.
- Si necesita mantenimiento.
- Si han aparecido nuevas amenazas.

El análisis de riesgos es un proceso continuo. Los controles deben revisarse cuando cambian los sistemas, el personal, los proveedores o las amenazas.

## 9. Actividades

### Actividad 1. Clasificación de controles

Clasifica cada medida como preventiva, detectiva o correctiva/de recuperación. Indica también si es principalmente técnica, organizativa o física:

1. Autenticación multifactor.
2. Registro de inicios de sesión.
3. Restauración de una copia de seguridad.
4. Formación contra el phishing.
5. Cerradura de una sala de servidores.
6. Sistema de detección de intrusiones.
7. Procedimiento de respuesta a incidentes.
8. Actualización de seguridad.

### Actividad 2. Relaciona riesgo y medida

Para cada situación, propone dos medidas diferentes y explica qué parte del riesgo reducen:

- Robo de credenciales.
- Pérdida de información por avería.
- Acceso físico no autorizado a un servidor.
- Propagación de malware entre equipos.
- Modificación no autorizada de datos.

### Actividad 3. Diseña capas de protección

Diseña una propuesta de defensa en profundidad para una cuenta de correo corporativa. Incluye al menos:

- Dos medidas preventivas.
- Una medida detectiva.
- Una medida de respuesta o recuperación.
- Una forma de comprobar que las medidas funcionan.
