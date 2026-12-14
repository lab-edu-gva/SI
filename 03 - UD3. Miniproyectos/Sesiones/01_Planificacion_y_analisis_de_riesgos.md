---
modulo: MF0486_3
titulo: Planificación de la seguridad y análisis de riesgos
tipo: material-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# 1. Planificación de la seguridad y análisis de riesgos

## 1.1. ¿Por qué una organización necesita planificar la seguridad?

La seguridad informática no consiste únicamente en instalar un antivirus o activar un cortafuegos. Una organización depende de sus sistemas para almacenar información, prestar servicios, comunicarse con clientes, emitir facturas y realizar operaciones internas. Si esos sistemas dejan de funcionar o la información se altera, las consecuencias pueden ser económicas, legales y reputacionales.

La planificación permite decidir **qué se debe proteger, frente a qué amenazas, con qué medidas y quién será responsable**. Sin planificación es habitual gastar dinero en herramientas que no resuelven los riesgos más importantes, dejar servicios críticos sin proteger o aplicar configuraciones diferentes en cada equipo.

La seguridad debe entenderse como un proceso continuo: analizar, decidir, implantar, comprobar y mejorar. No existe una configuración que garantice seguridad para siempre, porque cambian los sistemas, aparecen vulnerabilidades y evolucionan las amenazas.

### Objetivos de seguridad

- **Confidencialidad:** la información solo debe ser conocida por personas o sistemas autorizados.
- **Integridad:** los datos deben mantenerse correctos y completos; cualquier modificación debe estar autorizada y ser trazable.
- **Disponibilidad:** los sistemas y datos deben estar accesibles cuando se necesitan.
- **Autenticidad:** debemos poder verificar quién participa en una comunicación o quién ha generado una información.
- **Trazabilidad:** debe ser posible reconstruir qué usuario realizó una acción y cuándo.

Ejemplo: en una clínica, la confidencialidad impide que cualquier empleado consulte historiales médicos; la integridad evita que se modifique una prescripción sin autorización; la disponibilidad permite acceder a la información durante una consulta.

## 1.2. Activos: qué debemos proteger

Un activo es cualquier elemento que tenga valor para la organización y cuya pérdida, alteración o exposición pueda causar un perjuicio.

No son activos únicamente los ordenadores. También lo son:

1. Información: datos personales, contratos, facturas, diseños, bases de datos.
2. Hardware: servidores, portátiles, móviles, routers, switches y dispositivos de almacenamiento.
3. Software: sistemas operativos, aplicaciones, bases de datos y servicios.
4. Servicios: correo electrónico, página web, autenticación, copias de seguridad y conexión a Internet.
5. Personas: usuarios, administradores, proveedores y personal técnico.
6. Instalaciones: salas técnicas, cableado, armarios de comunicaciones y suministro eléctrico.
7. Reputación y continuidad del negocio.

Para inventariar activos conviene registrar identificador, descripción, propietario o responsable, ubicación, función, dependencia, criticidad y requisitos de protección. El inventario debe mantenerse actualizado: un equipo retirado no debe seguir apareciendo como servidor activo y un nuevo servicio en la nube debe incorporarse al análisis.

### Clasificación de la información

La organización puede clasificar la información según el daño que produciría su divulgación o pérdida. Una clasificación sencilla podría ser:

- Pública: información destinada a difundirse.
- Interna: información de uso habitual dentro de la organización.
- Confidencial: información cuyo acceso debe limitarse.
- Restringida: información especialmente sensible, con controles reforzados.

La clasificación debe traducirse en reglas concretas: quién puede acceder, dónde se almacena, cómo se transmite, cuánto tiempo se conserva y cómo se destruye.

## 1.3. Amenaza, vulnerabilidad, impacto y riesgo

Estos conceptos están relacionados, pero no significan lo mismo.

- **Amenaza:** circunstancia capaz de causar daño. Ejemplos: ransomware, incendio, robo, error humano o fallo eléctrico.
- **Vulnerabilidad:** debilidad que puede ser aprovechada. Ejemplos: software sin actualizar, contraseña débil, puerto innecesario abierto o ausencia de copias.
- **Impacto:** consecuencia que tendría la materialización del incidente.
- **Probabilidad:** posibilidad estimada de que ocurra.
- **Riesgo:** combinación de probabilidad e impacto.

Ejemplo: una empresa utiliza un servidor antiguo sin actualizar. La vulnerabilidad es la falta de parches; una amenaza puede ser la explotación remota de un fallo; el impacto podría ser la interrupción del servicio y la exposición de datos.

Una fórmula didáctica habitual es:

**Riesgo = Probabilidad × Impacto**

Se pueden asignar valores de 1 a 5. No es una medición científica exacta, sino una herramienta para comparar y priorizar. Si la probabilidad es 4 y el impacto 5, el nivel obtenido es 20, superior al de un riesgo con probabilidad 2 e impacto 2.

## 1.4. Cómo realizar un análisis de riesgos

Un procedimiento ordenado puede seguir estas fases:

1. Delimitar el alcance: qué departamentos, equipos, servicios y datos se analizan.
2. Identificar activos: elaborar el inventario.
3. Identificar amenazas: considerar ataques, errores, fallos y desastres.
4. Detectar vulnerabilidades: revisar configuraciones, versiones, permisos y procedimientos.
5. Estimar probabilidad e impacto.
6. Valorar el riesgo y establecer prioridades.
7. Seleccionar tratamientos y responsables.
8. Aceptar el riesgo residual o planificar nuevas medidas.
9. Revisar periódicamente el análisis.

### Ejemplo de matriz

| Activo               | Amenaza              | Vulnerabilidad                  | Probabilidad | Impacto | Riesgo |
| -------------------- | -------------------- | ------------------------------- | -----------: | ------: | -----: |
| Servidor de archivos | Ransomware           | Usuarios con permisos excesivos |            4 |       5 |     20 |
| Router               | Acceso no autorizado | Contraseña de fábrica           |            3 |       4 |     12 |
| Portátil             | Robo                 | Disco sin cifrar                |            3 |       4 |     12 |
| Web corporativa      | Explotación          | CMS desactualizado              |            4 |       3 |     12 |

La matriz ayuda a decidir por dónde empezar. No significa que los riesgos de menor puntuación puedan ignorarse: algunos pueden tener consecuencias legales o afectar a servicios esenciales.

## 1.5. Tratamiento del riesgo

Existen cuatro estrategias generales:

- **Evitar:** dejar de realizar la actividad que origina el riesgo.
- **Reducir:** aplicar controles para disminuir probabilidad o impacto.
- **Transferir:** trasladar parte de las consecuencias mediante contratos o seguros. La responsabilidad no desaparece necesariamente.
- **Aceptar:** asumir conscientemente el riesgo residual, con aprobación de quien tenga autoridad.

Ejemplo: si una empresa mantiene un servidor expuesto a Internet, puede reducir el riesgo actualizando el sistema, limitando puertos, implantando MFA y monitorizando accesos. También podría evitar la exposición directa colocando el servicio detrás de una arquitectura más segura.

## 1.6. Controles de seguridad

Los controles pueden clasificarse por su finalidad:

- Preventivos: intentan impedir el incidente (MFA, permisos mínimos, parcheado).
- Detectivos: permiten descubrirlo (registros, alertas, IDS).
- Correctivos: ayudan a recuperar el estado adecuado (restauración, eliminación de malware).
- Disuasorios: reducen la intención de actuar indebidamente (políticas y avisos).
- Compensatorios: ofrecen una protección alternativa cuando no puede aplicarse el control ideal.

También pueden ser administrativos, técnicos o físicos. Una política de contraseñas es administrativa; el cifrado es técnico; una cerradura es física.

## 1.7. Política, normas y procedimientos

Una política expresa las reglas generales y el compromiso de la organización. Una norma concreta requisitos obligatorios. Un procedimiento explica cómo ejecutar una tarea. Una guía ofrece recomendaciones.

Ejemplo:

- Política: los sistemas corporativos deben protegerse frente a accesos no autorizados.
- Norma: las cuentas administrativas no se utilizarán para tareas cotidianas.
- Procedimiento: pasos para crear una cuenta de administración separada.
- Guía: recomendaciones para elegir una contraseña robusta.

Una política útil debe indicar alcance, responsabilidades, reglas, excepciones, consecuencias y periodicidad de revisión. Un documento que nadie conoce ni aplica no mejora la seguridad.

## 1.8. Responsabilidades y ciclo de mejora

La dirección debe aprobar los objetivos y aceptar riesgos relevantes. El responsable de seguridad coordina medidas y seguimiento. El personal técnico implanta controles. Los usuarios deben cumplir las normas y comunicar incidentes. Los proveedores deben respetar las obligaciones acordadas.

La planificación se revisa cuando se incorpora un servicio, cambia la infraestructura, ocurre un incidente o se detecta una nueva amenaza importante. También debe revisarse periódicamente.

## Caso guiado

Una asesoría de 15 empleados utiliza un servidor de archivos, correo en la nube, Wi-Fi para trabajadores y visitantes, y portátiles que algunos empleados se llevan a casa. No dispone de inventario formal y las copias se conectan permanentemente al servidor.

Analiza:
1. Qué activos son críticos.
2. Qué amenazas pueden afectarles.
3. Qué vulnerabilidades aparecen en la descripción.
4. Qué tres riesgos atenderías primero y por qué.
5. Qué controles preventivos, detectivos y correctivos implantarías.
6. Quién debería aprobar los cambios y quién ejecutarlos.

No basta con escribir «instalar un antivirus»: hay que justificar qué riesgo reduce y cómo se comprobará su eficacia.

## Resumen

La planificación comienza por conocer los activos y su valor. El análisis de riesgos relaciona amenazas, vulnerabilidades, probabilidad e impacto. El tratamiento permite evitar, reducir, transferir o aceptar riesgos. Las políticas y procedimientos asignan responsabilidades y convierten las decisiones en actuaciones concretas.

## Autoevaluación

1. ¿En qué se diferencian amenaza y vulnerabilidad?
2. ¿Por qué un servicio también puede considerarse un activo?
3. ¿Qué dimensiones forman el riesgo en una matriz sencilla?
4. ¿Qué diferencia existe entre riesgo inherente y residual?
5. ¿Qué estrategia consiste en dejar de realizar una actividad?
6. ¿Por qué no debe utilizarse una cuenta administradora para tareas ordinarias?
7. ¿Qué diferencia hay entre política, norma y procedimiento?
8. ¿Qué información debería contener un inventario?
9. ¿Por qué debe revisarse el análisis de riesgos?
10. ¿Qué controles permiten detectar un incidente?
