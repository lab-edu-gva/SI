# **SI – Teoría intensiva de las sesiones 13 a 25**

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Duración:** 2 horas  
**Objetivo:** impartir los contenidos teóricos pendientes, manteniendo el orden de las sesiones originales y dejando las prácticas para después.

La explicación está preparada para que puedas impartirla directamente, con ejemplos sencillos y conceptos que conviene destacar en la pizarra.

## **Distribución del tiempo**

|Bloque|Sesiones|Tiempo|
|---|---|---|
|1. Análisis de impacto|13–15|20 min|
|2. Plan de implantación|16–20|30 min|
|3. Protección de datos|21–25|60 min|
|**Total**|**13 sesiones**|**110 min**|

Reservamos 10 minutos para introducir la clase, hacer transiciones y resolver dudas. Así no tienes que impartir las dos horas como si estuvieras narrando una subasta.

## **Bloque 1. Análisis de impacto (sesiones 13–15)**

20 minutos

### **1.1. ¿Qué es el análisis de impacto?**

El análisis de impacto permite determinar las consecuencias que tendría para una organización la interrupción, pérdida o alteración de sus sistemas de información.

No todos los sistemas tienen la misma importancia. Que deje de funcionar una impresora no tiene las mismas consecuencias que perder el acceso al sistema de nóminas o a la base de datos de clientes.

El objetivo es identificar qué procesos son críticos y cuánto tiempo puede soportar la organización que permanezcan interrumpidos.

### **1.2. La tríada de seguridad: CIA**

La seguridad de la información se fundamenta en tres propiedades:

| Propiedad        | Significado                                                         | Ejemplo                                                         |
| ---------------- | ------------------------------------------------------------------- | --------------------------------------------------------------- |
| Confidencialidad | Solo acceden quienes están autorizados.                             | Un trabajador no puede consultar las nóminas de sus compañeros. |
| Integridad       | La información es correcta y no se modifica indebidamente.          | Nadie puede alterar el importe de una factura sin autorización. |
| Disponibilidad   | La información y los sistemas están accesibles cuando se necesitan. | El sistema de ventas funciona durante el horario comercial.     |

Una organización debe valorar las tres propiedades. Un sistema puede estar disponible, pero ser inseguro si cualquier persona puede modificar sus datos.

### **1.3. Identificación de procesos críticos**

Un proceso crítico es aquel cuya interrupción puede provocar consecuencias importantes para la organización.

Para identificarlo se analizan:

- La importancia del proceso para la actividad empresarial.
    
- Las pérdidas económicas derivadas de su interrupción.
    
- Las consecuencias legales o contractuales.
    
- El impacto sobre los clientes y trabajadores.
    
- La dependencia de otros sistemas.
    

**Ejemplo:** una empresa de comercio electrónico necesita su plataforma de ventas, su base de datos de clientes y su sistema de pagos. Si alguno de ellos falla, puede dejar de vender o perder información.

### **1.4. Dependencias entre sistemas**

Los sistemas de información no funcionan de manera aislada.

Una aplicación puede depender de una base de datos, un servidor de autenticación, una conexión de red o un servicio externo.

Por eso, al analizar el impacto, no basta con estudiar el sistema que ha fallado: también hay que identificar qué otros servicios quedan afectados.

### **1.5. Tiempo de recuperación**

Dos conceptos importantes son:

- **RTO (Recovery Time Objective):** tiempo máximo objetivo para recuperar un servicio después de una interrupción.
    
- **RPO (Recovery Point Objective):** cantidad máxima de datos que la organización considera aceptable perder, expresada como tiempo.
    

Ejemplo:

Una empresa establece:

- RTO: 4 horas.
    
- RPO: 1 hora.
    

Esto significa que pretende recuperar el servicio en un máximo de cuatro horas y que acepta, como objetivo, perder como máximo una hora de datos.

El RTO y el RPO no son lo mismo: uno se refiere al tiempo de recuperación del servicio y el otro a la pérdida de información.

## **Bloque 2. Plan de implantación de seguridad (sesiones 16–20)**

30 minutos

### **2.1. ¿Qué es un plan de implantación?**

Es el documento que establece cómo se van a aplicar las medidas de seguridad necesarias para proteger los sistemas de información de una organización.

No consiste simplemente en instalar un antivirus o cambiar las contraseñas. Debe contemplar las necesidades de seguridad, los recursos disponibles, las responsabilidades y la forma de comprobar que las medidas funcionan.

Un plan debe responder a estas preguntas:

1. ¿Qué tenemos que proteger?
    
2. ¿Qué riesgos existen?
    
3. ¿Qué medidas debemos aplicar?
    
4. ¿Quién será responsable?
    
5. ¿Cuándo se aplicarán?
    
6. ¿Cómo comprobaremos su eficacia?
    

### **2.2. Situación actual y situación deseada**

Antes de implantar medidas es necesario conocer el estado de seguridad existente.

Se comparan dos situaciones:

**Situación actual:** medidas que ya están implantadas y funcionando.

**Situación deseada:** medidas necesarias para alcanzar un nivel de seguridad adecuado.

La diferencia entre ambas constituye la brecha de seguridad que debe corregirse.

Ejemplo:

Una empresa tiene copias de seguridad, pero nunca ha comprobado si puede restaurarlas.

La situación actual incluye la realización de copias, pero la situación deseada exige también comprobar su recuperación.

### **2.3. Selección de salvaguardas**

Una salvaguarda es una medida destinada a reducir un riesgo.

Las salvaguardas pueden clasificarse según su finalidad:

|Tipo|Función|Ejemplo|
|---|---|---|
|Preventiva|Evita que ocurra un incidente.|Control de acceso.|
|Detectiva|Permite detectar un incidente.|Registro de actividad.|
|Correctiva|Reduce las consecuencias o recupera el servicio.|Restauración de copias.|

También pueden ser:

- Técnicas: cortafuegos, cifrado, antivirus, autenticación multifactor.
    
- Organizativas: políticas, procedimientos y asignación de responsabilidades.
    
- Físicas: cerraduras, controles de acceso a instalaciones y protección frente a incendios.
    

La selección debe considerar el riesgo, la eficacia, el coste y la viabilidad de implantación.

**Idea importante:** no todas las medidas son necesarias en todas las organizaciones. La seguridad debe ser proporcional a los riesgos.

### **2.4. Niveles de seguridad, permisos y responsabilidades**

El control de acceso determina quién puede utilizar un sistema y qué acciones puede realizar.

Hay que distinguir:

- **Identificación:** indicar quién somos.
    
- **Autenticación:** demostrar que somos quien decimos ser.
    
- **Autorización:** determinar qué podemos hacer.
    

Ejemplo: un trabajador se identifica con su nombre de usuario, se autentica con su contraseña y obtiene autorización para consultar determinados documentos.

El principio de mínimo privilegio establece que cada usuario debe disponer únicamente de los permisos necesarios para realizar sus funciones.

También conviene aplicar la separación de funciones: las operaciones críticas no deberían depender de una única persona cuando sea posible evitarlo.

### **2.5. Fases del plan de implantación**

Un plan puede organizarse en las siguientes fases:

1. Inventario de activos y procesos.
    
2. Identificación y valoración de riesgos.
    
3. Definición de las medidas de seguridad.
    
4. Asignación de responsables y recursos.
    
5. Implantación de las medidas.
    
6. Comprobación de su eficacia.
    
7. Revisión y mejora continua.
    

El plan debe documentarse y actualizarse cuando cambien los sistemas, los procesos o los riesgos.

## **Bloque 3. Protección de datos personales (sesiones 21–25)**

60 minutos

### **3.1. Introducción al RGPD y la LOPDGDD**

El Reglamento General de Protección de Datos (RGPD) es la normativa europea que regula el tratamiento de datos personales.

En España se complementa con la Ley Orgánica 3/2018, de Protección de Datos Personales y garantía de los derechos digitales (LOPDGDD).

El objetivo es proteger los derechos y libertades de las personas físicas cuando se tratan sus datos personales.

Un dato personal es cualquier información relativa a una persona física identificada o identificable.

Ejemplos:

- Nombre y apellidos.
    
- DNI.
    
- Dirección de correo electrónico asociada a una persona.
    
- Dirección IP, cuando permite identificarla directa o indirectamente.
    
- Datos de salud.
    
- Información salarial.
    

No todos los datos personales tienen la misma sensibilidad. El RGPD establece categorías especiales de datos, como los relativos a la salud, el origen racial o étnico, las opiniones políticas o las convicciones religiosas.

### **3.2. ¿Qué es un tratamiento de datos?**

El tratamiento es cualquier operación realizada sobre datos personales, automatizada o no.

Por ejemplo:

- Recoger información de clientes.
    
- Almacenar datos de trabajadores.
    
- Consultar una base de datos.
    
- Modificar una dirección.
    
- Comunicar datos a otra empresa.
    
- Eliminar información.
    

Una empresa que conserva los datos de sus clientes está realizando un tratamiento, aunque no los consulte habitualmente.

### **3.3. Responsable y encargado del tratamiento**

**Responsable del tratamiento:** determina los fines y medios del tratamiento.

**Encargado del tratamiento:** trata datos personales por cuenta del responsable.

Ejemplo:

Una empresa utiliza un proveedor externo para gestionar sus nóminas.

La empresa que decide para qué se utilizan los datos es normalmente la responsable. El proveedor que los trata por cuenta de la empresa es el encargado.

El encargado debe actuar siguiendo las instrucciones del responsable y debe existir un contrato u otro instrumento jurídico que regule el tratamiento.

### **3.4. Principios fundamentales del RGPD**

El artículo 5 del RGPD establece los principios que deben respetarse:

|Principio|Explicación|
|---|---|
|Licitud, lealtad y transparencia|Los datos deben tratarse de forma legal y comprensible para la persona.|
|Limitación de la finalidad|Solo deben utilizarse para fines determinados y legítimos.|
|Minimización|Se deben recoger únicamente los datos necesarios.|
|Exactitud|Los datos deben ser correctos y mantenerse actualizados.|
|Limitación del plazo de conservación|No deben conservarse indefinidamente sin justificación.|
|Integridad y confidencialidad|Deben protegerse frente a accesos, pérdidas o alteraciones indebidas.|
|Responsabilidad proactiva|El responsable debe poder demostrar que cumple los principios.|

**Ejemplo de minimización:** si una empresa solo necesita un correo electrónico para enviar una factura, no debería exigir datos personales que no necesita para esa finalidad.

### **3.5. Bases jurídicas del tratamiento**

Para tratar datos personales debe existir una base jurídica válida.

Las principales son:

- Consentimiento de la persona.
    
- Ejecución de un contrato o aplicación de medidas precontractuales.
    
- Cumplimiento de una obligación legal.
    
- Protección de intereses vitales.
    
- Cumplimiento de una misión realizada en interés público o ejercicio de poderes públicos.
    
- Interés legítimo, cuando proceda y se respeten los derechos de las personas.
    

No todos los tratamientos necesitan consentimiento.

**Ejemplo:** una empresa puede tratar determinados datos de sus trabajadores para cumplir obligaciones laborales y de Seguridad Social, sin que tenga que basarse necesariamente en su consentimiento.

### **3.6. Derechos de las personas**

El RGPD reconoce diferentes derechos que permiten a las personas controlar sus datos.

|Derecho|Qué permite|
|---|---|
|Acceso|Saber si se están tratando datos personales y obtener acceso a ellos.|
|Rectificación|Corregir datos inexactos.|
|Supresión|Solicitar la eliminación de los datos cuando proceda.|
|Oposición|Oponerse a determinados tratamientos.|
|Limitación|Solicitar que se restrinja el tratamiento en ciertos supuestos.|
|Portabilidad|Recibir determinados datos en formato estructurado y transmitirlos a otro responsable.|

El derecho de supresión no es absoluto. Por ejemplo, puede no proceder cuando existe una obligación legal de conservar la información.

Las organizaciones deben disponer de procedimientos para atender las solicitudes y responder, con carácter general, en el plazo de un mes.

### **3.7. Registro de actividades de tratamiento**

El registro de actividades de tratamiento (RAT) documenta los tratamientos de datos personales realizados por una organización.

Entre otros aspectos, puede incluir:

- Identidad y datos de contacto del responsable.
    
- Finalidades del tratamiento.
    
- Categorías de personas y datos tratados.
    
- Destinatarios de los datos.
    
- Transferencias internacionales, cuando existan.
    
- Plazos previstos de supresión.
    
- Descripción general de las medidas de seguridad.
    

El artículo 30 del RGPD establece esta obligación, con determinadas excepciones para organizaciones de menos de 250 trabajadores.

La excepción es limitada: no se aplica cuando el tratamiento puede entrañar un riesgo, no es ocasional o incluye categorías especiales de datos o datos relativos a condenas e infracciones penales.

### **3.8. Medidas técnicas y organizativas**

El artículo 32 del RGPD exige aplicar medidas de seguridad adecuadas al riesgo.

**Medidas técnicas:**

- Control de acceso.
    
- Cifrado.
    
- Copias de seguridad.
    
- Protección frente a malware.
    
- Actualizaciones de seguridad.
    
- Registro y monitorización de accesos.
    

**Medidas organizativas:**

- Políticas de seguridad.
    
- Formación del personal.
    
- Procedimientos de gestión de incidentes.
    
- Asignación de responsabilidades.
    
- Acuerdos de confidencialidad.
    
- Revisión periódica de los permisos.
    

La seguridad no depende únicamente de la tecnología. Un sistema puede tener excelentes medidas técnicas y seguir siendo vulnerable si los trabajadores comparten contraseñas o desconocen los procedimientos.

### **3.9. Brechas de seguridad**

Una brecha de seguridad de datos personales es un incidente que provoca la destrucción, pérdida, alteración, comunicación o acceso no autorizado a datos personales.

Ejemplos:

- Un ordenador con datos personales es robado.
    
- Un trabajador envía información a un destinatario equivocado.
    
- Un atacante accede a una base de datos.
    
- Se pierden datos personales por un fallo técnico.
    

Cuando se produce una brecha, el responsable debe:

1. Detectar y analizar el incidente.
    
2. Contenerlo y limitar sus consecuencias.
    
3. Documentarlo.
    
4. Evaluar el riesgo para los derechos y libertades de las personas.
    
5. Notificarlo a la autoridad de control cuando proceda.
    

Si la brecha puede entrañar un riesgo para los derechos y libertades, debe notificarse a la autoridad de control sin dilación indebida y, de ser posible, dentro de las 72 horas desde que se tiene constancia.

Si es probable que entrañe un alto riesgo, también deberá comunicarse a las personas afectadas, salvo que se cumpla alguna de las excepciones previstas en el RGPD.

**Importante:** no todas las brechas deben notificarse a la autoridad, pero todas deben documentarse.

### **3.10. Infracciones y sanciones**

El incumplimiento del RGPD puede dar lugar a sanciones administrativas.

El artículo 83 contempla dos niveles máximos:

- Hasta 10 millones de euros o el 2 % del volumen de negocio anual global, para determinadas infracciones.
    
- Hasta 20 millones de euros o el 4 % del volumen de negocio anual global, para las infracciones más graves.
    

Se aplica el importe que corresponda según los criterios legales, teniendo en cuenta la gravedad, duración, intencionalidad, medidas adoptadas y otras circunstancias.

Las sanciones no son automáticas ni se imponen siempre por el importe máximo.

## **Cierre de la clase (10 minutos)**

Para terminar, puedes resumir toda la teoría con estas cinco ideas:

1. **Analizar el impacto:** determinar qué sistemas son críticos y qué consecuencias tendría su interrupción.
    
2. **Planificar la seguridad:** identificar riesgos, seleccionar salvaguardas y asignar responsabilidades.
    
3. **Controlar los accesos:** cada usuario debe disponer únicamente de los permisos necesarios.
    
4. **Proteger los datos personales:** tratar los datos de forma lícita, transparente y segura.
    
5. **Gestionar los incidentes:** detectar, documentar y responder adecuadamente a las brechas de seguridad.
    

La idea que debería quedar clara al alumnado es que la seguridad informática no consiste únicamente en instalar herramientas: implica conocer los riesgos, proteger los sistemas, establecer procedimientos y cumplir las obligaciones legales.

**Nota para ti:** esta es una condensación didáctica de los contenidos que tenemos identificados para las sesiones 13–25. No es una reproducción literal de los documentos originales, y he desarrollado los apartados de protección de datos conforme al RGPD y la LOPDGDD.