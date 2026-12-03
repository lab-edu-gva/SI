# S15 – Seguridad física y ambiental

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque de trabajo:** Protección física de instalaciones y equipos  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Comprender la importancia de la seguridad física en los sistemas informáticos.
- Identificar amenazas sobre instalaciones, equipos y soportes.
- Reconocer controles de acceso físico.
- Conocer medidas de protección eléctrica, ambiental y contra incendios.
- Proponer medidas para proteger una sala técnica.

## 2. ¿Qué es la seguridad física?

La seguridad física reúne las medidas destinadas a proteger personas, instalaciones, equipos y soportes frente a daños, robos, manipulaciones o accesos no autorizados.

La seguridad lógica protege sistemas mediante cuentas, permisos, software y configuraciones. La seguridad física protege el entorno material en el que funcionan esos sistemas.

Ambas son necesarias. Un servidor puede tener una configuración lógica excelente, pero si cualquier persona puede entrar en la sala y desconectarlo, la organización sigue expuesta.

## 3. Amenazas físicas y ambientales

Entre las amenazas más habituales se encuentran:

- Robo o pérdida de equipos.
- Acceso no autorizado a salas técnicas.
- Manipulación o sabotaje.
- Incendios y humo.
- Inundaciones y fugas de agua.
- Temperaturas excesivas.
- Humedad o polvo.
- Cortes y fluctuaciones eléctricas.
- Fallos de climatización.
- Daños accidentales durante obras o mantenimiento.

La organización debe identificar qué amenazas son relevantes según su ubicación, instalaciones y actividad.

## 4. Control de acceso físico

El objetivo es permitir la entrada únicamente a personas autorizadas y dejar constancia cuando sea necesario.

Medidas habituales:

- Cerraduras y llaves controladas.
- Tarjetas de proximidad.
- Códigos de acceso.
- Sistemas biométricos cuando estén justificados y cumplan la normativa.
- Registro de visitantes.
- Acompañamiento de personas externas.
- Cámaras de videovigilancia cuando sean adecuadas y legales.
- Separación de zonas según su nivel de sensibilidad.

No todas las personas necesitan acceder a todas las zonas. La sala de servidores, por ejemplo, debería tener un acceso mucho más restringido que una zona común.

## 5. Protección de equipos y soportes

Los equipos deben instalarse y almacenarse de forma que se reduzcan los riesgos de robo, manipulación y daño accidental.

Buenas prácticas:

- Colocar servidores y equipos de comunicaciones en armarios o salas controladas.
- Sujetar físicamente equipos que puedan ser sustraídos.
- Evitar dejar portátiles desatendidos en espacios públicos.
- Guardar soportes extraíbles bajo llave.
- Etiquetar e inventariar los equipos.
- Borrar o destruir de forma segura los soportes antes de reutilizarlos o retirarlos.
- Evitar que documentación sensible quede a la vista.

Los soportes de copias de seguridad deben protegerse y, cuando proceda, almacenarse en una ubicación separada del sistema principal.

## 6. Protección eléctrica

Los sistemas informáticos necesitan un suministro eléctrico estable.

### 6.1. SAI

Un sistema de alimentación ininterrumpida (SAI o UPS) proporciona energía temporal cuando falla el suministro eléctrico.

Puede permitir:

- Mantener equipos funcionando durante un periodo limitado.
- Realizar un apagado ordenado.
- Evitar pérdidas derivadas de cortes breves.
- Filtrar o proteger frente a determinadas alteraciones eléctricas, según el modelo.

Un SAI no sustituye a un generador ni garantiza autonomía indefinida. Debe dimensionarse, mantenerse y probarse.

### 6.2. Protección eléctrica adicional

- Instalación eléctrica adecuada.
- Protección frente a sobretensiones.
- Puesta a tierra.
- Circuitos dimensionados para la carga.
- Revisiones realizadas por personal cualificado.
- Etiquetado y orden de cableado.

No se deben realizar intervenciones eléctricas sin la cualificación y autorización necesarias.

## 7. Protección ambiental

Los equipos pueden sufrir daños por temperatura, humedad, polvo o agua.

Medidas habituales:

- Climatización adecuada.
- Sensores de temperatura y humedad.
- Alarmas ante condiciones anómalas.
- Limpieza y mantenimiento.
- Detección de fugas de agua.
- Evitar ubicar equipos críticos bajo conducciones de agua.
- Mantener despejadas las entradas y salidas de aire.

La temperatura adecuada depende de los equipos y de las recomendaciones del fabricante. No existe un único valor válido para cualquier instalación.

## 8. Protección contra incendios

Un incendio puede destruir equipos y soportes, interrumpir servicios y poner en peligro a las personas.

Medidas posibles:

- Detectores de humo y sistemas de alarma.
- Sistemas de extinción adecuados al riesgo y a la instalación.
- Mantenimiento de los sistemas de protección.
- Orden y limpieza para reducir materiales combustibles.
- Planes de evacuación.
- Formación del personal.
- Separación y protección de zonas técnicas.

La seguridad de las personas tiene prioridad sobre la recuperación de los equipos. Ante un incendio se deben seguir los procedimientos de emergencia y no intentar intervenir sin formación.

## 9. Seguridad física y continuidad

La protección física debe formar parte de los planes de continuidad y recuperación.

Una organización debería conocer:

- Qué instalaciones son críticas.
- Cuánto tiempo puede funcionar sin ellas.
- Qué equipos o servicios alternativos existen.
- Dónde se encuentran las copias de seguridad.
- Cómo recuperar la actividad tras un daño físico.
- Quién coordina la respuesta.

Una copia guardada junto al servidor puede perderse en el mismo incendio, inundación o robo. La separación física y la protección de las copias son esenciales.

## 10. Ejemplo guiado: sala de servidores

Una pequeña empresa tiene un servidor instalado en un almacén sin cerradura especial. La sala no dispone de climatización dedicada, hay cajas almacenadas junto al equipo y las copias están en un disco USB conectado permanentemente.

Problemas detectados:

| Problema | Riesgo | Medida posible |
|---|---|---|
| Acceso sin control | Manipulación o robo | Restringir y registrar accesos |
| Temperatura elevada | Fallo de equipos | Climatización y sensores |
| Cajas junto al servidor | Obstáculos y carga combustible | Orden y limpieza |
| Copia conectada permanentemente | Pérdida conjunta ante incidente | Copias aisladas y externas |
| Sin protección ante cortes | Apagado brusco | SAI dimensionado y probado |

## 11. Actividades

### Actividad 1. Clasificación

Indica si cada medida es principalmente de control de acceso, protección eléctrica, ambiental, contra incendios o protección de equipos:

1. Tarjeta de proximidad.
2. SAI.
3. Sensor de temperatura.
4. Detector de humo.
5. Armario cerrado para equipos de comunicaciones.
6. Registro de visitantes.
7. Protección frente a sobretensiones.
8. Sensor de fugas de agua.

### Actividad 2. Inspección de una instalación

Imagina que visitas una sala donde hay un servidor, un switch y un router.

Elabora una lista de diez comprobaciones que realizarías para evaluar su seguridad física y ambiental. Para cada comprobación indica qué riesgo intenta evitar.

### Actividad 3. Propuesta de mejora

Diseña una propuesta para mejorar la sala de servidores del ejemplo guiado.

Incluye al menos:

- Dos medidas de control de acceso.
- Dos medidas ambientales o eléctricas.
- Una medida contra incendios.
- Una mejora para proteger las copias de seguridad.
- Un procedimiento de revisión periódica.

Justifica por qué priorizarías cada medida.
