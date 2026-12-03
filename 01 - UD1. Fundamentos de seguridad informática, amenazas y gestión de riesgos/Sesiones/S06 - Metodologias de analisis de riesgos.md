# S06 – Metodologías de análisis de riesgos

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Unidad:** Fundamentos de seguridad informática y gestión de riesgos  
**Duración orientativa:** 55 minutos

## 1. Objetivos

Al finalizar la sesión podrás:

- Explicar por qué se utilizan metodologías para analizar riesgos.
- Diferenciar un análisis cualitativo de uno cuantitativo.
- Reconocer la finalidad de MAGERIT e ISO/IEC 27005.
- Identificar las principales fases de un proceso de análisis de riesgos.
- Relacionar activos, amenazas, vulnerabilidades, impactos y riesgos.

## 2. ¿Por qué utilizar una metodología?

Una organización puede tener cientos de activos y enfrentarse a numerosas amenazas: malware, errores humanos, robos, fallos eléctricos, incendios o accesos no autorizados.

No todos los problemas tienen la misma importancia. La caída de un servidor que gestiona pedidos puede detener la actividad de una empresa; la avería de un ordenador auxiliar quizá solo afecte a una persona.

Una metodología proporciona un procedimiento ordenado y repetible para estudiar los riesgos y decidir dónde conviene invertir recursos.

Un proceso habitual incluye:

1. Definir el alcance del análisis.
2. Identificar y valorar los activos.
3. Identificar amenazas y vulnerabilidades.
4. Estimar probabilidad e impacto.
5. Evaluar y priorizar los riesgos.
6. Seleccionar medidas de tratamiento.
7. Documentar y revisar los resultados.

## 3. Análisis cualitativo y cuantitativo

### 3.1. Análisis cualitativo

Clasifica los riesgos mediante categorías, por ejemplo: muy bajo, bajo, medio, alto y crítico.

| Riesgo | Probabilidad | Impacto |
|---|---|---|
| Robo de un portátil | Media | Alto |
| Caída del servidor principal | Baja | Muy alto |
| Phishing a empleados | Alta | Alto |
| Avería de una impresora secundaria | Media | Bajo |

**Ventajas:** es sencillo, rápido y útil cuando no existen datos económicos fiables.

**Limitaciones:** las categorías pueden depender del criterio de quienes realizan el análisis. Es importante definir qué significa cada nivel para que distintas personas valoren de forma coherente.

### 3.2. Análisis cuantitativo

Intenta expresar el impacto o las pérdidas mediante cantidades numéricas, normalmente económicas.

Ejemplo: una interrupción del sistema de ventas puede ocasionar:

- 1.500 € de ventas no realizadas.
- 600 € de horas de trabajo improductivas.
- 400 € de recuperación técnica.

El coste estimado del incidente sería de 2.500 €, sin contar posibles daños reputacionales o consecuencias legales.

**Ventajas:** facilita comparar escenarios y justificar inversiones.

**Limitaciones:** requiere datos fiables y algunos impactos son difíciles de convertir en dinero.

### 3.3. Comparación

| Aspecto | Cualitativo | Cuantitativo |
|---|---|---|
| Resultado | Categorías | Valores numéricos |
| Datos necesarios | Estimaciones y criterios | Datos medibles y supuestos |
| Complejidad | Generalmente menor | Generalmente mayor |
| Uso habitual | Priorización inicial | Estimación económica |

No son enfoques incompatibles: una organización puede combinarlos.

## 4. MAGERIT

MAGERIT es la **Metodología de Análisis y Gestión de Riesgos de los Sistemas de Información**. Se desarrolló en el ámbito de la Administración Pública española para ayudar a estudiar y gestionar los riesgos de los sistemas de información.

MAGERIT proporciona conceptos, actividades y técnicas para analizar qué puede ocurrir, qué consecuencias tendría y qué medidas pueden reducir el riesgo.

### 4.1. Elementos que se analizan

- **Activos:** elementos que tienen valor para la organización: información, aplicaciones, equipos, redes, instalaciones o servicios.
- **Amenazas:** sucesos que pueden causar daños: malware, robo, incendio, error humano o fallo eléctrico.
- **Vulnerabilidades:** debilidades que pueden facilitar que una amenaza cause daños: software sin actualizar, contraseñas débiles o ausencia de copias.
- **Impacto:** consecuencias que tendría la materialización de una amenaza.
- **Riesgo:** combinación de la posibilidad de que ocurra un escenario y la gravedad de sus consecuencias.

### 4.2. Dimensiones de seguridad

Para valorar la importancia de la información y los sistemas se suelen considerar estas dimensiones:

| Dimensión | Pregunta que permite plantear |
|---|---|
| Confidencialidad | ¿Quién puede consultar la información? |
| Integridad | ¿Puede modificarse sin autorización o quedar incorrecta? |
| Disponibilidad | ¿Está accesible cuando se necesita? |
| Autenticidad | ¿Podemos comprobar quién es el usuario o el origen de la información? |
| Trazabilidad | ¿Podemos reconstruir quién hizo qué y cuándo? |

Ejemplo: en una aplicación de nóminas, la confidencialidad es esencial porque contiene datos personales; la integridad también es crítica porque una modificación incorrecta puede provocar pagos erróneos.

## 5. ISO/IEC 27005

ISO/IEC 27005 es una norma internacional que ofrece orientación para gestionar los riesgos relacionados con la seguridad de la información.

Está vinculada a la familia ISO/IEC 27000. En particular:

- **ISO/IEC 27001** establece requisitos para un sistema de gestión de seguridad de la información.
- **ISO/IEC 27005** proporciona orientación para la gestión de riesgos de seguridad de la información.

La gestión de riesgos no se realiza una sola vez. Debe revisarse cuando cambian los sistemas, aparecen nuevas amenazas o se producen incidentes.

## 6. Opciones para tratar un riesgo

Una vez evaluado, la organización puede decidir:

1. **Evitarlo:** dejar de realizar la actividad que lo origina.
2. **Modificarlo o reducirlo:** aplicar controles para disminuir su probabilidad o impacto.
3. **Compartirlo o transferir parte de sus consecuencias:** por ejemplo, mediante un seguro o un contrato con un proveedor.
4. **Aceptarlo:** asumirlo de forma consciente, justificada y documentada.

Contratar un seguro no evita un ciberataque ni sustituye las medidas técnicas y organizativas.

## 7. Ejemplo guiado

Una asesoría almacena información fiscal y laboral en un servidor.

Situación detectada:

- El servidor no tiene copias externas.
- El sistema operativo está desactualizado.
- Varios trabajadores comparten una cuenta.
- No se revisan los registros de acceso.

| Escenario | Debilidad | Posible consecuencia |
|---|---|---|
| Ransomware | Sistema desactualizado | Cifrado de archivos |
| Acceso indebido | Cuenta compartida | Acceso difícil de atribuir |
| Borrado accidental | Sin copias externas | Pérdida de información |
| Uso indebido | Sin revisión de registros | Detección tardía |

El análisis permite justificar medidas como actualizar, separar cuentas, limitar permisos, realizar copias externas y revisar registros.

## 8. Actividades

### Actividad 1. Comprueba conceptos

Responde con tus palabras:

1. ¿Qué problema resuelve una metodología de análisis de riesgos?
2. ¿En qué se diferencia un análisis cualitativo de uno cuantitativo?
3. ¿Qué significa MAGERIT?
4. ¿Qué relación existe entre ISO/IEC 27001 e ISO/IEC 27005?
5. ¿Por qué el análisis de riesgos debe revisarse periódicamente?
6. Explica las cinco dimensiones de seguridad.

### Actividad 2. Decisiones de tratamiento

Indica qué opción de tratamiento aplicarías y justifica tu decisión:

1. Una empresa deja de utilizar una aplicación antigua que no puede actualizarse y que expone datos.
2. Una empresa instala autenticación multifactor para reducir el riesgo de robo de cuentas.
3. Una empresa contrata un seguro que cubre determinados costes derivados de incidentes.
4. Una empresa documenta que acepta temporalmente un riesgo bajo mientras planifica una renovación.

### Actividad 3. Mini análisis

Elige uno de los escenarios de la asesoría del apartado 7. Identifica el activo afectado, la amenaza, la vulnerabilidad, el impacto y una medida de tratamiento.
