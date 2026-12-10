---

title: "MF0486_3 - Seguridad en equipos informáticos"  
type: temario  
module: "MF0486_3"  
duration: 90  
organism: LABORA  
tags:

- seguridad-informatica
    
- LABORA
    
- MF0486_3
    
- formacion-profesional
    

---
---

title: "Gestores de contraseñas y protección de credenciales"  
course: "MF0486_3 - Seguridad en equipos informáticos"  
unit: "UD1 - Fundamentos de seguridad informática, amenazas y gestión de riesgos"  
type: "Sesión teórico-práctica"  
duration: "3 horas"  
level: "Inicial"  
tags:

- seguridad-informatica
    
- contraseñas
    
- gestores-de-contraseñas
    
- bitwarden
    
- MFA
    

---

# Gestores de contraseñas y protección de credenciales

## 1. Objetivos de aprendizaje

Al finalizar esta sesión, el alumnado será capaz de:

- Comprender los riesgos de utilizar contraseñas débiles o repetidas.
    
- Conocer qué es un gestor de contraseñas y cómo funciona.
    
- Aprender a crear y proteger una contraseña maestra.
    
- Guardar, organizar, generar y recuperar credenciales.
    
- Conocer la autenticación multifactor (MFA).
    
- Aplicar buenas prácticas de seguridad en el uso diario.
    

## 2. Distribución temporal

|Parte|Contenido|Duración|
|---|---|---|
|1|Teoría: contraseñas y seguridad|60 minutos|
|2|Práctica guiada con Bitwarden|90 minutos|
|3|Práctica autónoma|25 minutos|
|4|Evaluación y reflexión|5 minutos|
|**Total**||**180 minutos**|

---

# PARTE 1. TEORÍA: LAS CONTRASEÑAS Y SU SEGURIDAD

## 3. ¿Por qué son importantes las contraseñas?

Las contraseñas son uno de los mecanismos de autenticación más utilizados para proteger el acceso a sistemas informáticos.

Las utilizamos continuamente:

- Correo electrónico.
    
- Redes sociales.
    
- Banca electrónica.
    
- Aplicaciones de trabajo.
    
- Plataformas educativas.
    
- Servicios en la nube.
    
- Equipos y dispositivos personales.
    

Una contraseña funciona como una llave digital. Si alguien consigue esa llave, puede acceder a la información o los servicios protegidos por ella.

El problema es que muchas personas utilizan contraseñas fáciles de recordar, pero también fáciles de adivinar.

### 3.1. Ejemplos de contraseñas inseguras

|Contraseña|Problema|
|---|---|
|`123456`|Extremadamente predecible.|
|`password`|Muy habitual.|
|`maria123`|Puede deducirse información personal.|
|`admin`|Credencial predeterminada frecuente.|
|`Casa2025`|Patrón sencillo de adivinar.|

**Idea importante:** una contraseña no es segura simplemente porque tenga números y símbolos. También importa su longitud, imprevisibilidad y que no se reutilice.

## 4. Principales problemas de las contraseñas

### 4.1. Contraseñas débiles

Son aquellas que pueden adivinarse fácilmente mediante técnicas automatizadas o información personal.

Ejemplo:

Una persona utiliza el nombre de su mascota y su año de nacimiento. Si esa información aparece en redes sociales, un atacante puede utilizarla para intentar acceder a sus cuentas.

### 4.2. Reutilización de contraseñas

Consiste en utilizar la misma contraseña en diferentes servicios.

Imaginemos esta situación:

1. Una persona utiliza la misma contraseña para su correo electrónico.
    
2. También la utiliza en una tienda online.
    
3. La tienda online sufre una filtración de datos.
    
4. Los atacantes consiguen direcciones de correo y contraseñas.
    
5. Prueban esas credenciales en otros servicios.
    

Este ataque se conoce como **credential stuffing**.

Una filtración en un servicio puede poner en peligro el resto de las cuentas cuando se reutilizan las mismas credenciales.

### 4.3. Guardar contraseñas en lugares inseguros

Algunos ejemplos de malas prácticas:

- Escribir contraseñas en notas adhesivas.
    
- Guardarlas en documentos de texto sin protección.
    
- Enviarlas por WhatsApp o correo electrónico.
    
- Guardarlas en hojas de cálculo sin cifrar.
    
- Compartirlas con otras personas.
    

### 4.4. Phishing

El phishing es una técnica mediante la cual un atacante intenta engañar al usuario para que facilite sus credenciales.

Por ejemplo, recibe un correo que parece proceder de su banco y le solicita que acceda a un enlace para verificar su cuenta.

El enlace lleva a una página falsa que imita la página original.

El usuario introduce su contraseña y el atacante la obtiene.

Un gestor de contraseñas puede ayudar a detectar algunos intentos de suplantación porque normalmente no autocompleta credenciales en dominios diferentes, pero no sustituye la comprobación de la dirección web.

---

## 5. ¿Qué es un gestor de contraseñas?

Un gestor de contraseñas es una aplicación diseñada para almacenar, organizar y proteger credenciales de acceso.

En lugar de recordar decenas de contraseñas, el usuario necesita recordar principalmente una contraseña maestra.

El gestor permite:

- Almacenar nombres de usuario.
    
- Guardar contraseñas.
    
- Generar contraseñas aleatorias.
    
- Organizar credenciales.
    
- Buscar cuentas guardadas.
    
- Sincronizar información entre dispositivos, según el servicio.
    
- Facilitar el autocompletado en páginas web y aplicaciones.
    

### 5.1. Gestores de contraseñas conocidos

**Bitwarden**

Gestor de contraseñas con versión gratuita y aplicaciones para diferentes plataformas. Es el que utilizaremos en la práctica.

Web oficial: [https://bitwarden.com/](https://bitwarden.com/)

**1Password**

Gestor comercial con funciones avanzadas para particulares y organizaciones.

Web oficial: [https://1password.com/](https://1password.com/)

**KeePassXC**

Gestor gratuito y de código abierto que permite almacenar las contraseñas en una base de datos local.

Web oficial: [https://keepassxc.org/](https://keepassxc.org/)

## 6. ¿Cómo funciona un gestor de contraseñas?

La mayoría de gestores modernos utilizan una bóveda cifrada.

Una bóveda es un espacio donde se almacenan las credenciales de forma protegida.

El funcionamiento general es el siguiente:

1. El usuario crea una cuenta.
    
2. Establece una contraseña maestra.
    
3. El gestor utiliza mecanismos criptográficos para proteger la bóveda.
    
4. El usuario guarda sus credenciales.
    
5. Cuando necesita una contraseña, se autentica y desbloquea la bóveda.
    
6. El gestor muestra o autocompleta la información autorizada.
    

### 6.1. ¿Qué significa cifrar?

El cifrado consiste en transformar información legible en información que no puede entenderse sin disponer de los mecanismos adecuados para descifrarla.

Por ejemplo:

- Texto original: `MiContraseña123`
    
- Información cifrada: una representación aparentemente ilegible.
    

No debemos confundir cifrado con codificación. El cifrado requiere una clave o mecanismo criptográfico para recuperar la información original.

### 6.2. ¿Qué ocurre si alguien roba la base de datos?

Si el gestor está correctamente diseñado y configurado, el atacante no debería poder leer directamente las contraseñas almacenadas.

Sin embargo, la seguridad depende de:

- La implementación del gestor.
    
- La fortaleza de la contraseña maestra.
    
- Los mecanismos de derivación de claves.
    
- La protección del dispositivo.
    
- La seguridad de la cuenta y sus mecanismos de recuperación.
    

Por eso es importante utilizar gestores fiables, mantenerlos actualizados y proteger la contraseña maestra.

## 7. La contraseña maestra

La contraseña maestra es la credencial que permite acceder a la bóveda.

Es especialmente importante porque puede proteger todas las demás contraseñas.

Debe cumplir estas características:

- Ser larga.
    
- Ser difícil de adivinar.
    
- No utilizarse en ningún otro servicio.
    
- No contener datos personales evidentes.
    
- No compartirse con nadie.
    

Una buena opción es utilizar una frase de contraseña formada por varias palabras aleatorias.

Ejemplo ficticio:

`Montaña-Café-Reloj-Nube-Verde`

**Importante:** no se debe utilizar este ejemplo literalmente. Está publicado en el material de clase.

### 7.1. ¿Qué pasa si olvidamos la contraseña maestra?

Dependiendo del gestor, puede que no sea posible recuperar la bóveda.

En los gestores con cifrado de extremo a extremo, el proveedor normalmente no puede recuperar los datos cifrados sin las claves adecuadas.

Por eso es importante conservar de forma segura la información de recuperación que ofrezca el servicio.

## 8. Generadores de contraseñas

Los gestores suelen incorporar generadores de contraseñas aleatorias.

Permiten establecer:

- Longitud.
    
- Letras mayúsculas.
    
- Letras minúsculas.
    
- Números.
    
- Símbolos.
    

Por ejemplo, podemos generar una contraseña de 20 caracteres con diferentes tipos de caracteres.

Una contraseña aleatoria y diferente para cada servicio dificulta que una filtración afecte a otras cuentas.

## 9. Autenticación multifactor (MFA)

La autenticación multifactor añade una segunda comprobación además de la contraseña.

Los factores pueden pertenecer a distintas categorías:

|Factor|Ejemplo|
|---|---|
|Algo que sabes|Contraseña o PIN.|
|Algo que tienes|Móvil o llave de seguridad.|
|Algo que eres|Huella dactilar o reconocimiento facial.|

Por ejemplo, al iniciar sesión podemos introducir nuestra contraseña y después confirmar la identidad mediante una aplicación de autenticación.

Esto dificulta el acceso no autorizado incluso cuando alguien conoce nuestra contraseña.

No todos los métodos tienen la misma seguridad. Una llave de seguridad o passkey resistente al phishing suele ofrecer mayor protección frente a la suplantación que un código enviado por SMS.

---

# PARTE 2. PRÁCTICA GUIADA: UTILIZAR BITWARDEN

**Duración aproximada: 90 minutos**

## 10. Herramientas necesarias

- Un ordenador con conexión a Internet.
    
- Un navegador web actualizado.
    
- Una cuenta de demostración en Bitwarden.
    
- Papel para anotar las conclusiones.
    

No requiere instalación.

### Norma de seguridad antes de comenzar

Todos los alumnos utilizarán datos ficticios.

No se introducirán:

- Contraseñas personales.
    
- Cuentas reales.
    
- Datos bancarios.
    
- Credenciales utilizadas fuera de clase.
    

Si se crea una cuenta real en un servicio externo, se hará con autorización y siguiendo las condiciones del servicio. Para una práctica colectiva, es preferible utilizar cuentas de demostración o trabajar con una bóveda de pruebas.

## 11. Actividad 1. Acceder al gestor

1. Abrir el navegador.
    
2. Entrar en la siguiente dirección:
    
    [https://vault.bitwarden.com/](https://vault.bitwarden.com/)
    
3. Identificar las opciones de acceso y registro.
    
4. Observar qué información solicita el servicio.
    
5. Acceder con una cuenta de demostración o crear una siguiendo las indicaciones del profesor.
    

### Preguntas para el alumno

- ¿Qué es una bóveda?
    
- ¿Qué diferencia existe entre iniciar sesión y desbloquear una bóveda?
    
- ¿Por qué no debemos utilizar una contraseña maestra débil?
    

## 12. Actividad 2. Crear una contraseña maestra segura

El alumno debe comprender que esta contraseña es especialmente importante.

1. Pensar en una frase larga formada por palabras aleatorias.
    
2. Evitar nombres propios, fechas y datos personales.
    
3. No utilizar ninguno de los ejemplos publicados en este documento.
    
4. Comprobar que cumple los requisitos que indique el gestor.
    
5. Guardarla únicamente siguiendo las instrucciones de seguridad del profesor.
    

### Ejercicio de reflexión

¿Cuál de estas dos contraseñas consideras más adecuada?

- `Perro123`
    
- `Ventana-Río-Cobre-Planeta`
    

La segunda es más larga y menos predecible como frase, aunque una contraseña realmente segura debe utilizar palabras aleatorias y no frases conocidas o publicadas.

## 13. Actividad 3. Crear nuestra primera credencial

Vamos a guardar una cuenta ficticia.

1. Acceder a la bóveda.
    
2. Buscar la opción para añadir un elemento.
    
3. Seleccionar el tipo de elemento de inicio de sesión.
    
4. Introducir los siguientes datos:
    

|Campo|Valor|
|---|---|
|Nombre|Correo de pruebas|
|Usuario|[alumno01@ejemplo.test](mailto:alumno01@ejemplo.test)|
|Contraseña|Clave ficticia de la práctica|
|Dirección web|[https://ejemplo.test](https://ejemplo.test)|

5. Guardar el elemento.
    
6. Comprobar que aparece en la lista de credenciales.
    
7. Abrirlo y revisar sus campos.
    

**Explicación:** el gestor permite almacenar la información de cada servicio en un registro independiente. De esta forma, no necesitamos utilizar una única contraseña para todas nuestras cuentas.

## 14. Actividad 4. Generar una contraseña segura

Ahora vamos a utilizar una de las funciones más importantes del gestor.

1. Abrir el generador de contraseñas.
    
2. Seleccionar una longitud de 20 caracteres.
    
3. Activar mayúsculas.
    
4. Activar minúsculas.
    
5. Activar números.
    
6. Activar símbolos.
    
7. Generar una contraseña.
    
8. Copiarla en el registro ficticio de la práctica.
    
9. Guardar los cambios.
    

### Preguntas

- ¿Por qué es mejor generar una contraseña aleatoria?
    
- ¿Qué ventajas tiene una contraseña de 20 caracteres frente a otra de 8?
    
- ¿Por qué no debemos utilizar la misma contraseña en diferentes servicios?
    

## 15. Actividad 5. Organizar nuestras contraseñas

Un gestor permite guardar muchas credenciales. Si no las organizamos, encontrar una cuenta puede resultar complicado.

Vamos a crear cinco registros ficticios:

|Servicio|Usuario ficticio|
|---|---|
|Correo|[correo01@ejemplo.test](mailto:correo01@ejemplo.test)|
|Tienda online|[cliente01@ejemplo.test](mailto:cliente01@ejemplo.test)|
|Plataforma educativa|[alumno01@ejemplo.test](mailto:alumno01@ejemplo.test)|
|Red social|[usuario01@ejemplo.test](mailto:usuario01@ejemplo.test)|
|Almacenamiento en nube|[nube01@ejemplo.test](mailto:nube01@ejemplo.test)|

El alumno debe:

1. Crear los cinco registros.
    
2. Asignar un nombre identificativo a cada uno.
    
3. Generar una contraseña diferente para cada servicio.
    
4. Guardar cada contraseña en su registro.
    
5. Crear carpetas o utilizar la organización disponible en el gestor.
    
6. Clasificar las credenciales.
    

**Resultado esperado:** cinco servicios, cinco usuarios ficticios y cinco contraseñas diferentes.

## 16. Actividad 6. Buscar y recuperar una contraseña

Ahora vamos a comprobar cómo se recuperan las credenciales.

1. Acceder a la lista de elementos.
    
2. Buscar el registro de la tienda online.
    
3. Abrirlo.
    
4. Localizar el campo de contraseña.
    
5. Mostrarla utilizando la opción correspondiente.
    
6. Volver a ocultarla.
    
7. Copiarla utilizando la función del gestor.
    

### Reflexión

¿Qué ventajas tiene este procedimiento frente a guardar las contraseñas en un documento de texto?

## 17. Actividad 7. Activar la autenticación multifactor

Vamos a conocer la autenticación multifactor.

1. Entrar en la configuración de la cuenta.
    
2. Localizar las opciones de seguridad.
    
3. Identificar los métodos de autenticación multifactor disponibles.
    
4. Observar qué métodos ofrece el servicio.
    
5. Explicar al profesor qué diferencia existe entre contraseña y segundo factor.
    

Si se dispone de una cuenta de demostración apropiada, se puede activar MFA siguiendo las instrucciones del servicio.

No se deben compartir códigos de autenticación ni utilizar dispositivos personales de otros compañeros.

---

# PARTE 3. PRÁCTICA AUTÓNOMA: EL RETO DE LAS CINCO CUENTAS

**Duración aproximada: 25 minutos**

Ahora los alumnos deberán realizar el ejercicio sin seguir las instrucciones paso a paso.

### Objetivo

Construir una bóveda organizada que permita administrar cinco cuentas ficticias.

### Requisitos

1. Crear cinco registros de inicio de sesión.
    
2. Utilizar cinco nombres de usuario diferentes.
    
3. Generar cinco contraseñas aleatorias.
    
4. Utilizar una longitud mínima de 16 caracteres.
    
5. Evitar repetir contraseñas.
    
6. Organizar los registros por categorías.
    
7. Localizar una credencial mediante el buscador.
    
8. Explicar qué función cumple la contraseña maestra.
    
9. Explicar qué aporta MFA.
    

### Lista de comprobación

- He creado cinco registros diferentes.
    
- Cada registro tiene un usuario ficticio.
    
- He generado cinco contraseñas diferentes.
    
- Todas las contraseñas tienen al menos 16 caracteres.
    
- He organizado los registros.
    
- He encontrado una credencial utilizando el buscador.
    
- Puedo explicar qué es una contraseña maestra.
    
- Puedo explicar qué es MFA.
    

---

# PARTE 4. EVALUACIÓN Y REFLEXIÓN FINAL

**Duración aproximada: 5 minutos**

Los alumnos responderán individualmente:

1. ¿Qué es un gestor de contraseñas?
    
2. ¿Qué diferencia existe entre una contraseña débil y una robusta?
    
3. ¿Por qué es peligroso reutilizar contraseñas?
    
4. ¿Qué función tiene la contraseña maestra?
    
5. ¿Qué significa que una bóveda esté cifrada?
    
6. ¿Para qué sirve un generador de contraseñas?
    
7. ¿Qué es la autenticación multifactor?
    
8. ¿Un gestor de contraseñas evita todos los ataques de phishing? Justifica la respuesta.
    

## 18. Criterios de evaluación

|Criterio|Puntuación|
|---|---|
|Crear y acceder a la bóveda|1 punto|
|Crear cinco credenciales|2 puntos|
|Generar contraseñas seguras|2 puntos|
|Organizar las credenciales|1 punto|
|Buscar y recuperar información|1 punto|
|Comprender la contraseña maestra|1 punto|
|Comprender el cifrado y MFA|2 puntos|
|**Total**|**10 puntos**|

---

# 19. Conclusión de la sesión

Un gestor de contraseñas permite mejorar nuestros hábitos de seguridad porque facilita utilizar credenciales largas, aleatorias y diferentes para cada servicio.

Sin embargo, no debemos olvidar tres reglas:

1. Proteger especialmente la contraseña maestra.
    
2. Activar MFA siempre que sea posible.
    
3. No confiar ciegamente en ninguna aplicación: mantener los dispositivos actualizados y comprobar siempre las páginas web donde introducimos nuestras credenciales.
    

**Mensaje final:** no necesitamos recordar cincuenta contraseñas. Necesitamos aprender a protegerlas correctamente.

---

## 20. Recursos utilizados

- Bitwarden: [https://bitwarden.com/](https://bitwarden.com/)
    
- Bitwarden Web Vault: [https://vault.bitwarden.com/](https://vault.bitwarden.com/)
    
- 1Password: [https://1password.com/](https://1password.com/)
    
- KeePassXC: [https://keepassxc.org/](https://keepassxc.org/)
    

## 21. Ubicación del material

`04 - SI/UD1 - Fundamentos de seguridad informática, amenazas y gestión de riesgos/Sesiones/SXX - Gestores de contraseñas.md`