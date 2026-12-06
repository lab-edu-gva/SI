---
asignatura: Seguridad Informática
modulo: MF0486_3
sesion: S32
duracion: 3 horas de teoría
estado: preparado
tags: [SI, wifi, redes-inalambricas]
---

# S32. Seguridad de redes inalámbricas

## Objetivos
- Reconocer riesgos propios de las redes Wi-Fi.
- Comparar mecanismos de protección habituales.
- Proponer una configuración segura para una red corporativa.

## 1. Particularidades del medio inalámbrico
La señal de radio puede alcanzar espacios fuera de las instalaciones. Un atacante no necesita conectar físicamente un cable para intentar observar o interactuar con la red. La seguridad depende del cifrado, autenticación, configuración de puntos de acceso y segmentación.

## 2. Autenticación y cifrado
WPA2 y WPA3 son familias de mecanismos de seguridad Wi-Fi. WPA3 mejora aspectos de protección, aunque la seguridad efectiva depende de dispositivos compatibles y configuración correcta. Las redes abiertas no proporcionan protección inalámbrica equivalente; HTTPS protege la comunicación con servicios web, pero no convierte una red abierta en una red corporativa confiable.

En entornos empresariales, la autenticación basada en 802.1X y un servidor de autenticación permite credenciales individuales y revocación por usuario. Una clave compartida es más difícil de atribuir y, si se divulga, puede requerir cambiarla para todos.

## 3. Riesgos habituales
- Contraseñas débiles o reutilizadas.
- Punto de acceso configurado de forma insegura.
- Red de invitados con acceso a sistemas internos.
- Punto de acceso no autorizado o malicioso.
- Firmware obsoleto.
- WPS habilitado sin necesidad.
- Mala cobertura que lleva a configuraciones improvisadas.

## 4. SSID y ocultación
El SSID identifica la red. Ocultarlo no constituye una medida de seguridad sólida: puede descubrirse mediante observación del tráfico y no sustituye a la autenticación ni al cifrado.

Cambiar el nombre predeterminado puede ayudar a la administración, pero no debe confundirse con proteger el acceso.

## 5. Segmentación
Separar redes de empleados, invitados, dispositivos IoT y administración limita movimientos laterales. La red de invitados debe permitir el acceso necesario a Internet, no a recursos internos. Las reglas entre segmentos deben ser explícitas y revisadas.

## 6. Administración del punto de acceso
Cambiar credenciales administrativas predeterminadas, actualizar firmware, restringir administración desde redes de confianza, desactivar servicios innecesarios y respaldar la configuración. Los registros deben permitir investigar conexiones y cambios relevantes.

## 7. Detección de puntos de acceso no autorizados
Comparar los puntos de acceso observados con el inventario autorizado. Un SSID conocido no demuestra que el punto sea legítimo: puede existir suplantación. La investigación debe validar ubicación, dirección física, configuración y responsable, sin conectarse ni interferir con redes ajenas.

## 8. Diseño recomendado
- Cifrado moderno compatible con los equipos.
- Credenciales individuales cuando sea viable.
- Red de invitados aislada.
- Administración restringida.
- Firmware mantenido.
- Inventario y revisión periódica.
- Cobertura planificada, evitando extender señal innecesariamente.

## Resumen
La seguridad Wi-Fi combina autenticación, cifrado, configuración, segmentación y supervisión. Ocultar el SSID o usar una contraseña compartida no sustituye un diseño seguro.

## Preguntas de repaso
1. ¿Por qué la señal inalámbrica amplía la superficie de ataque?
2. Compara clave compartida y autenticación individual.
3. ¿Por qué ocultar el SSID no es suficiente?
4. ¿Qué debe impedir la segmentación de invitados?
5. ¿Qué indicios revisarías ante un punto de acceso desconocido?
