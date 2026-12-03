# S13 – Autenticación y protección de credenciales

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque de trabajo:** Protección lógica de sistemas  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Reconocer los principales mecanismos de autenticación.
- Comprender los riesgos de las contraseñas débiles o reutilizadas.
- Conocer la autenticación multifactor.
- Diferenciar contraseñas, códigos temporales, certificados y biometría.
- Aplicar buenas prácticas de protección de credenciales.

## 2. ¿Qué es la autenticación?

La autenticación es el proceso mediante el cual un sistema comprueba la identidad que afirma tener un usuario, dispositivo o servicio.

No debe confundirse con la autorización: superar la autenticación no significa tener permiso para acceder a todos los recursos.

Ejemplo: un trabajador puede iniciar sesión correctamente en la red corporativa, pero solo tendrá acceso a las carpetas que correspondan a su función.

## 3. Contraseñas

Una contraseña es un secreto que el usuario conoce y utiliza para demostrar su identidad.

### 3.1. Riesgos habituales

- Contraseñas cortas o fáciles de adivinar.
- Reutilización de la misma contraseña en distintos servicios.
- Uso de datos personales evidentes.
- Compartir contraseñas.
- Guardarlas en documentos sin protección.
- Introducirlas en páginas falsas.
- Utilizar equipos infectados que registran las pulsaciones.

### 3.2. Buenas prácticas

- Utilizar contraseñas largas y difíciles de adivinar.
- No reutilizar contraseñas entre servicios.
- Utilizar un gestor de contraseñas fiable.
- Activar autenticación multifactor cuando esté disponible.
- No compartir credenciales.
- Cambiar las credenciales cuando exista sospecha de compromiso.
- Evitar reglas de cambio periódico arbitrarias si no existe indicio de compromiso o una obligación específica; deben seguirse las políticas aplicables y las recomendaciones vigentes.

Una frase de contraseña larga y única suele ser más fácil de recordar y más resistente que una clave corta con sustituciones previsibles.

## 4. Gestores de contraseñas

Un gestor permite almacenar credenciales en una bóveda protegida.

Ventajas:

- Facilita utilizar contraseñas distintas.
- Puede generar claves aleatorias.
- Reduce la necesidad de memorizar muchas contraseñas.
- Puede advertir de credenciales débiles o repetidas, según la herramienta.

Precauciones:

- Proteger la cuenta maestra con una credencial robusta y MFA.
- Descargar la herramienta desde su fuente oficial.
- Mantenerla actualizada.
- Proteger los mecanismos de recuperación.
- No dejar la bóveda abierta en equipos compartidos.

## 5. Autenticación multifactor (MFA)

MFA exige dos o más factores de categorías distintas.

### 5.1. Factores

| Categoría | Ejemplo |
|---|---|
| Conocimiento | Contraseña o PIN |
| Posesión | Llave de seguridad o dispositivo |
| Inherencia | Huella o reconocimiento facial |

Ejemplo: contraseña más llave de seguridad.

### 5.2. Métodos habituales

- Códigos de un solo uso mediante aplicación autenticadora.
- Notificaciones de aprobación.
- Llaves físicas de seguridad.
- Códigos enviados por SMS.
- Certificados digitales.
- Biometría, normalmente combinada con otros mecanismos.

No todos los métodos ofrecen la misma resistencia. El SMS puede ser vulnerable a ataques como el intercambio fraudulento de SIM. Las llaves de seguridad resistentes al phishing ofrecen una protección mayor frente a páginas falsas.

## 6. Certificados digitales

Un certificado digital vincula una identidad con una clave pública y está firmado por una entidad emisora de confianza.

Puede utilizarse para:

- Autenticación.
- Firma electrónica.
- Establecimiento de comunicaciones seguras, según el contexto.

Un certificado no es lo mismo que una contraseña. Se basa en criptografía de clave pública y debe protegerse especialmente la clave privada asociada.

## 7. Biometría

La biometría utiliza características físicas o de comportamiento para reconocer a una persona.

Ejemplos:

- Huella dactilar.
- Reconocimiento facial.
- Reconocimiento de voz.

Ventajas:

- Puede facilitar el acceso.
- Evita tener que recordar una credencial.

Limitaciones y precauciones:

- La biometría no es un secreto que pueda cambiarse fácilmente si se compromete.
- Puede presentar errores de reconocimiento.
- Debe protegerse la información biométrica.
- Su uso debe respetar la normativa de protección de datos aplicable.

## 8. Ataques contra credenciales

### Fuerza bruta

Se prueban numerosas combinaciones hasta encontrar una válida.

### Diccionario

Se prueban palabras y contraseñas frecuentes.

### Credential stuffing

Se utilizan credenciales filtradas de otros servicios para intentar acceder a nuevas cuentas.

### Phishing

Se engaña al usuario para que entregue sus credenciales en una página o comunicación falsa.

### Keylogging

Un programa o dispositivo registra las pulsaciones del teclado para capturar información.

Medidas de protección: MFA resistente al phishing cuando sea posible, limitación de intentos, detección de accesos anómalos, formación, protección de dispositivos y gestión segura de credenciales.

## 9. Actividades

### Actividad 1. Clasifica los factores

Indica a qué categoría pertenece cada elemento:

1. Contraseña.
2. Llave de seguridad USB.
3. Huella dactilar.
4. PIN.
5. Aplicación autenticadora instalada en un móvil.
6. Reconocimiento facial.

### Actividad 2. Analiza escenarios

Para cada situación identifica el ataque o debilidad y propone dos medidas:

- Una persona reutiliza la contraseña de su correo en una tienda online.
- Un trabajador recibe un correo que le pide iniciar sesión urgentemente.
- Una cuenta administrativa solo utiliza una contraseña.
- Un empleado guarda todas sus contraseñas en una hoja de cálculo sin cifrar.

### Actividad 3. Diseña una autenticación segura

Propón un sistema de autenticación para el acceso remoto de administradores a los servidores de una empresa.

Explica qué factores utilizarías, cómo protegerías las credenciales y qué medidas aplicarías ante la pérdida del dispositivo de autenticación.
