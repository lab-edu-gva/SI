# S14 – Seguridad de la información y cifrado

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque de trabajo:** Protección de la información  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Comprender por qué se cifra la información.
- Diferenciar cifrado simétrico y asimétrico.
- Reconocer la función de las funciones hash.
- Identificar usos habituales del cifrado.
- Conocer buenas prácticas para proteger información almacenada y transmitida.

## 2. ¿Qué es el cifrado?

El cifrado transforma información legible (texto en claro) en información que no puede comprenderse directamente (texto cifrado), utilizando un algoritmo y una clave.

Su finalidad principal es proteger la confidencialidad frente a personas que no disponen de la clave necesaria.

Ejemplo: si un portátil es robado y su disco está cifrado correctamente, el atacante tendrá más dificultades para consultar los archivos almacenados.

El cifrado no evita por sí solo todos los incidentes. Si un usuario autorizado tiene el equipo desbloqueado o el malware actúa dentro de su sesión, la información puede quedar expuesta.

## 3. Cifrado simétrico

Utiliza una misma clave secreta para cifrar y descifrar.

Es eficiente y adecuado para proteger grandes cantidades de información.

Ejemplo conceptual:

1. El emisor cifra un archivo utilizando una clave secreta.
2. Envía el archivo cifrado.
3. El receptor utiliza la misma clave para descifrarlo.

El principal reto es compartir la clave de forma segura. Si una persona no autorizada obtiene esa clave, puede descifrar los datos protegidos con ella.

Un algoritmo moderno conocido de cifrado simétrico es AES.

## 4. Cifrado asimétrico

Utiliza un par de claves relacionadas:

- **Clave pública:** puede compartirse.
- **Clave privada:** debe mantenerse protegida.

En un ejemplo de confidencialidad, una persona cifra un mensaje con la clave pública del destinatario y solo la clave privada correspondiente permite descifrarlo.

También se utilizan operaciones de clave privada y pública en sistemas de firma digital, aunque la firma no debe confundirse con el cifrado.

Un algoritmo conocido de criptografía asimétrica es RSA. También existen sistemas basados en curvas elípticas.

## 5. Uso combinado de criptografía

En muchos sistemas se combinan ambos tipos:

1. Se establece o acuerda un secreto mediante mecanismos de clave pública.
2. Se utiliza una clave simétrica para proteger la comunicación.
3. Se emplean mecanismos de autenticación e integridad para detectar manipulaciones.

Este enfoque permite aprovechar la eficiencia del cifrado simétrico y las ventajas de los mecanismos asimétricos.

## 6. Funciones hash

Una función hash transforma una entrada de longitud variable en una salida de longitud fija.

Características deseables de una función hash criptográfica:

- Es difícil recuperar la entrada original a partir del hash.
- Es difícil encontrar dos entradas diferentes con el mismo resultado.
- Un pequeño cambio en la entrada produce un resultado muy diferente.

Usos:

- Comprobar la integridad de archivos.
- Verificar descargas.
- Construir mecanismos de firma digital.
- Almacenar verificadores de contraseñas mediante esquemas específicos.

**Importante:** un hash no es cifrado. No se descifra con una clave para recuperar el texto original.

Para almacenar contraseñas no debe utilizarse un hash rápido sin más. Se emplean algoritmos específicos de derivación de claves para contraseñas, como Argon2id, scrypt, bcrypt o PBKDF2, con parámetros adecuados y sal individual.

## 7. Integridad, autenticidad y firma digital

El cifrado protege principalmente la confidencialidad, pero la seguridad de la información necesita más propiedades.

- **Integridad:** permite detectar modificaciones no autorizadas.
- **Autenticidad:** permite comprobar el origen o identidad asociada a un mensaje.
- **Firma digital:** utiliza criptografía para vincular una firma a unos datos y permitir verificar su autenticidad e integridad, de acuerdo con el sistema empleado.

Una firma digital no equivale a una imagen de una firma manuscrita pegada en un documento.

## 8. Cifrado en situaciones reales

### 8.1. Cifrado de disco

Protege los datos almacenados en ordenadores y portátiles. Es especialmente importante en dispositivos que pueden perderse o ser robados.

### 8.2. Cifrado de comunicaciones

Protocolos como TLS protegen las comunicaciones entre aplicaciones y servicios, por ejemplo, al acceder a una web mediante HTTPS.

### 8.3. Cifrado de copias de seguridad

Ayuda a proteger los datos si los soportes de copia se pierden, se roban o quedan expuestos.

### 8.4. Cifrado de dispositivos móviles

Protege la información almacenada en teléfonos y tabletas, especialmente cuando se combinan cifrado, bloqueo seguro y gestión adecuada del dispositivo.

## 9. Gestión de claves

La protección depende también de cómo se gestionan las claves:

- Generarlas mediante mecanismos seguros.
- Limitar quién puede acceder a ellas.
- Guardarlas en ubicaciones protegidas.
- Realizar copias de recuperación cuando sea necesario.
- Revocarlas o sustituirlas si se comprometen.
- Evitar incluirlas en código fuente o documentos públicos.

Perder una clave puede significar perder el acceso a la información cifrada. Por eso, la recuperación debe planificarse sin debilitar la protección.

## 10. Actividades

### Actividad 1. Distingue conceptos

Explica con tus palabras:

1. Cifrado simétrico y asimétrico.
2. Clave pública y clave privada.
3. Hash y cifrado.
4. Confidencialidad e integridad.
5. Cifrado de disco y cifrado de comunicaciones.

### Actividad 2. Selecciona la protección

Indica qué mecanismo o combinación de mecanismos utilizarías en cada caso y justifica la respuesta:

- Proteger los archivos de un portátil que puede salir de la empresa.
- Comprobar que un instalador descargado no ha sido modificado.
- Proteger la comunicación entre un navegador y una web.
- Permitir que una persona compruebe quién ha firmado digitalmente un documento.
- Almacenar de forma segura las contraseñas de los usuarios de una aplicación.

### Actividad 3. Analiza un incidente

Un trabajador pierde un portátil que contiene documentación de clientes. El equipo tenía contraseña de inicio de sesión, pero no tenía cifrado de disco.

Responde:

1. ¿Qué protección ofrecía la contraseña?
2. ¿Qué protección habría añadido el cifrado de disco?
3. ¿Qué otras medidas deberían existir?
4. ¿Qué pasos debería seguir la empresa al conocer la pérdida?
