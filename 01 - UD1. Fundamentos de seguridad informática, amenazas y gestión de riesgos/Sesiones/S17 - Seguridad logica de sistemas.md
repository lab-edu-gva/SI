# S17 – Seguridad lógica de sistemas

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque:** Protección lógica de sistemas  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Diferenciar seguridad física y lógica.
- Identificar los principales mecanismos de protección lógica.
- Comprender la protección por capas.
- Reconocer riesgos de configuraciones inseguras.
- Diseñar medidas básicas para proteger un equipo y una red.

## 2. ¿Qué es la seguridad lógica?

La seguridad lógica comprende los mecanismos técnicos y administrativos que controlan el acceso y el uso de sistemas, aplicaciones y datos.

Incluye:
- Identificación y autenticación.
- Autorización y permisos.
- Gestión de cuentas.
- Cifrado.
- Actualizaciones.
- Protección antimalware.
- Registro y monitorización.
- Segmentación de redes.
- Copias de seguridad.

La seguridad lógica debe coordinarse con la seguridad física. Un acceso remoto muy protegido no sirve de mucho si una persona puede manipular directamente el equipo sin controles físicos.

## 3. Principios básicos

### 3.1. Mínimo privilegio

Cada usuario, aplicación o servicio debe disponer únicamente de los permisos necesarios.

### 3.2. Necesidad de conocer

El acceso a la información se concede cuando la función de la persona lo requiere.

### 3.3. Separación de funciones

Las tareas críticas se distribuyen entre diferentes personas o roles para reducir errores, abusos y fraudes.

### 3.4. Denegación por defecto

Si no existe una autorización explícita, el acceso debe denegarse. Es un principio habitual en cortafuegos y controles de acceso.

### 3.5. Defensa en profundidad

Se utilizan varias capas de protección para que el fallo de un control no deje el sistema completamente expuesto.

## 4. Protección del sistema operativo

Medidas habituales:

- Instalar únicamente componentes necesarios.
- Mantener el sistema actualizado.
- Eliminar o deshabilitar cuentas innecesarias.
- Evitar el uso cotidiano de cuentas administrativas.
- Configurar bloqueo de pantalla.
- Establecer permisos adecuados.
- Activar mecanismos de protección integrados.
- Revisar servicios y aplicaciones de inicio.
- Habilitar registros relevantes.
- Proteger el acceso de recuperación.

## 5. Protección de aplicaciones y datos

Las aplicaciones también deben configurarse de forma segura:

- Utilizar versiones mantenidas.
- Eliminar cuentas de demostración y credenciales predeterminadas.
- Proteger paneles de administración.
- Validar los datos recibidos.
- Limitar permisos de las cuentas de servicio.
- Cifrar información sensible.
- Evitar almacenar secretos en código o repositorios públicos.
- Registrar operaciones importantes.

Los datos deben clasificarse para determinar quién puede consultarlos, modificarlos, compartirlos o eliminarlos.

## 6. Protección antimalware y monitorización

Las herramientas antimalware ayudan a detectar o bloquear software malicioso. No sustituyen a las actualizaciones, las copias, el control de acceso ni la formación.

La monitorización permite observar el funcionamiento de sistemas y detectar anomalías. Puede incluir:
- Intentos de inicio de sesión fallidos.
- Elevaciones de privilegios.
- Cambios de configuración.
- Conexiones de red inusuales.
- Instalación de software.
- Alertas de protección.

Los registros deben protegerse frente a modificaciones y revisarse con una periodicidad adecuada.

## 7. Segmentación de redes

Consiste en dividir una red en zonas con reglas de comunicación controladas.

Ejemplo:
- Red de usuarios.
- Red de servidores.
- Red de invitados.
- Red de administración.
- Red de dispositivos IoT.

La segmentación limita los movimientos de un atacante si un equipo queda comprometido. No basta con crear redes separadas: hay que definir y aplicar reglas entre ellas.

## 8. Ejemplo guiado

Una empresa tiene todos los equipos en la misma red. Los trabajadores utilizan cuentas administrativas y el servidor comparte carpetas con permisos abiertos.

Mejoras posibles:
1. Crear cuentas estándar para el trabajo cotidiano.
2. Reservar cuentas administrativas para tareas concretas.
3. Separar servidores y equipos de usuario.
4. Limitar permisos por departamento.
5. Actualizar sistemas y aplicaciones.
6. Revisar registros y alertas.
7. Mantener copias protegidas y probar su restauración.

## 9. Actividades

### Actividad 1. Identifica el principio

Relaciona cada situación con mínimo privilegio, necesidad de conocer, separación de funciones, denegación por defecto o defensa en profundidad:

1. Un empleado solo accede a las carpetas de su departamento.
2. Una conexión no permitida se bloquea.
3. Una persona solicita y otra aprueba un pago.
4. Se combinan MFA, alertas y bloqueo de cuenta.
5. Un técnico utiliza una cuenta estándar para tareas normales.

### Actividad 2. Auditoría básica

Una empresa presenta estas características:
- Todos usan la misma cuenta local de administrador.
- El sistema operativo no se actualiza.
- La red de invitados llega al servidor interno.
- No se revisan registros.
- Los permisos de carpetas son iguales para todos.

Identifica cinco riesgos y propone una medida concreta para cada uno.

### Actividad 3. Diseño por capas

Diseña una arquitectura básica de protección para una oficina con diez ordenadores, un servidor y una Wi-Fi de invitados. Explica qué zonas crearías, qué accesos permitirías y qué controles aplicarías.
