---
modulo: MF0486_3
titulo: Auditoría integral e informes técnicos de seguridad
tipo: material-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# 7. Auditoría integral e informes técnicos de seguridad

## 7.1. Qué es una auditoría de seguridad

Una auditoría de seguridad es una revisión sistemática para comprobar si los controles implantados son adecuados, están correctamente configurados y funcionan como se espera.

No consiste en ejecutar herramientas al azar ni en buscar fallos sin autorización. Debe tener un objetivo, un alcance, unas reglas y un responsable.

Una auditoría puede revisar:
- Inventario de activos.
- Cuentas y permisos.
- Actualizaciones.
- Servicios y puertos.
- Cortafuegos.
- Segmentación.
- Copias de seguridad.
- Registros y monitorización.
- Seguridad física.
- Procedimientos e incidentes.

## 7.2. Auditoría, análisis de vulnerabilidades y prueba de penetración

Son actividades relacionadas, pero distintas:

- Auditoría: evalúa controles, procedimientos y evidencias frente a criterios definidos.
- Análisis de vulnerabilidades: identifica debilidades conocidas o configuraciones inseguras.
- Prueba de penetración: intenta demostrar, dentro de un alcance autorizado, si determinadas debilidades pueden explotarse para alcanzar objetivos.

Un escaneo automatizado puede producir falsos positivos y no sustituye el análisis profesional. Una prueba de penetración no debe ejecutarse sin autorización, alcance, horarios y condiciones acordadas.

## 7.3. Alcance y autorización

Antes de empezar hay que definir:
- Sistemas incluidos y excluidos.
- Direcciones IP, dominios y aplicaciones autorizados.
- Tipo de pruebas permitidas.
- Horarios.
- Contactos responsables.
- Tratamiento de datos encontrados.
- Procedimiento ante un incidente.
- Límites de impacto y disponibilidad.

El alcance evita afectar accidentalmente a terceros o sistemas que no forman parte del trabajo.

## 7.4. Recogida de evidencias

Las conclusiones deben apoyarse en evidencias verificables. Ejemplos:
- Capturas de configuración.
- Listados de servicios.
- Versiones instaladas.
- Exportación de reglas.
- Registros de eventos.
- Resultados de pruebas.
- Entrevistas documentadas.
- Procedimientos aprobados.

Una evidencia debe permitir identificar qué se comprobó, cuándo, en qué sistema y con qué resultado. Hay que protegerla porque puede contener direcciones internas, nombres de usuario o datos sensibles.

## 7.5. Comprobaciones técnicas básicas

Una revisión defensiva puede incluir:

**Inventario:** comparar equipos detectados con inventario oficial.

**Actualizaciones:** comprobar versiones y estado de parches.

**Cuentas:** buscar cuentas inactivas, compartidas o privilegiadas sin justificación.

**Servicios:** revisar servicios activos y puertos en escucha.

**Firewall:** comprobar reglas, excepciones y registros.

**Permisos:** verificar acceso a carpetas y recursos.

**Copias:** revisar fecha, alcance, protección y resultados de restauración.

**Registros:** confirmar que se generan, conservan y revisan.

Las herramientas deben utilizarse de forma controlada y sobre sistemas autorizados.

## 7.6. Interpretación de hallazgos

Un hallazgo debe describir:
1. Qué se ha observado.
2. En qué activo.
3. Qué criterio no se cumple.
4. Qué riesgo implica.
5. Qué evidencia lo respalda.
6. Qué recomendación se propone.

Conviene distinguir:
- No conformidad: incumplimiento de un requisito definido.
- Debilidad: condición que reduce la seguridad.
- Observación: aspecto que conviene vigilar o mejorar.
- Buena práctica: control que funciona correctamente.

No todo hallazgo tiene la misma gravedad. Debe priorizarse según impacto, probabilidad, exposición, facilidad de explotación y criticidad del activo.

## 7.7. Priorización de medidas

Una clasificación sencilla puede utilizar:
- Crítica: requiere actuación inmediata por riesgo grave.
- Alta: debe corregirse con prioridad.
- Media: requiere planificación y seguimiento.
- Baja: mejora recomendable o riesgo limitado.

La prioridad debe justificarse. Una contraseña por defecto en un servicio administrativo expuesto puede ser crítica; un registro documental incompleto en un sistema aislado puede tener menor urgencia, aunque también deba corregirse.

## 7.8. Elaboración del informe

Un informe profesional debe ser claro para dos públicos: responsables que necesitan comprender el riesgo y técnicos que deben aplicar la solución.

Estructura recomendada:

1. Portada y control de versión.
2. Resumen ejecutivo.
3. Objetivo y alcance.
4. Metodología y limitaciones.
5. Sistemas revisados.
6. Hallazgos.
7. Clasificación de riesgos.
8. Recomendaciones.
9. Plan de acción y responsables.
10. Anexos y evidencias.

El resumen ejecutivo debe explicar la situación general sin saturar de detalles técnicos. El apartado de hallazgos debe permitir reproducir la comprobación.

## 7.9. Plan de acción

Una recomendación sin responsable ni fecha puede quedarse en papel. El plan de acción debe incluir:
- Acción correctora.
- Riesgo que aborda.
- Responsable.
- Prioridad.
- Fecha objetivo.
- Recursos necesarios.
- Evidencia de cierre.
- Estado.

Ejemplo:

| Hallazgo | Acción | Prioridad | Responsable | Evidencia |
|---|---|---|---|---|
| Cuenta compartida | Crear cuentas individuales | Alta | Sistemas | Listado de cuentas |
| Copias conectadas permanentemente | Separar y proteger copias | Alta | Sistemas | Prueba de restauración |
| Invitados acceden a red interna | Segmentar y filtrar | Media/Alta | Redes | Pruebas de conectividad |

## 7.10. Verificación y seguimiento

Tras aplicar una medida hay que comprobar que resuelve el problema y no genera otros. Por ejemplo, cerrar un puerto debe ir acompañado de una prueba de que el servicio sigue funcionando desde los orígenes autorizados.

El hallazgo no debería marcarse como cerrado solo porque alguien indique que ha realizado el cambio. Debe existir evidencia verificable.

Las auditorías posteriores permiten comprobar si las medidas se mantienen y si han aparecido nuevas debilidades.

## 7.11. Ética y confidencialidad

El auditor debe respetar el alcance, proteger la información y comunicar hallazgos por canales autorizados. No debe acceder a datos que no necesita, divulgar vulnerabilidades ni conservar copias innecesarias.

La autorización debe ser explícita. Tener conocimientos técnicos o acceso a una red no concede permiso para analizarla.

## Caso integrador

Una empresa de 20 personas presenta esta situación:
- No existe inventario actualizado.
- Todos los empleados comparten una cuenta para una carpeta.
- El servidor tiene servicios que nadie sabe explicar.
- El acceso remoto está publicado directamente.
- Los invitados utilizan la misma red que los empleados.
- Las copias se realizan en un disco conectado permanentemente.
- No se revisan los registros.

Prepara un informe resumido que contenga:
1. Alcance y limitaciones.
2. Al menos seis hallazgos.
3. Riesgo y prioridad de cada uno.
4. Recomendación concreta.
5. Responsable propuesto.
6. Evidencia necesaria para cerrar cada hallazgo.

## Resumen

Una auditoría requiere autorización, alcance, metodología y evidencias. Los hallazgos deben ser claros, priorizados y acompañados de recomendaciones verificables. El informe debe convertirse en un plan de acción con responsables y seguimiento.

## Autoevaluación

1. ¿Qué diferencia hay entre auditoría y prueba de penetración?
2. ¿Por qué debe definirse el alcance?
3. ¿Qué características debe tener una evidencia?
4. ¿Qué es un falso positivo?
5. ¿Qué información debe incluir un hallazgo?
6. ¿Cómo se priorizan los riesgos?
7. ¿Qué debe contener el resumen ejecutivo?
8. ¿Por qué una recomendación necesita responsable y fecha?
9. ¿Cuándo puede cerrarse un hallazgo?
10. ¿Por qué es imprescindible la autorización?
