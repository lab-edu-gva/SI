---
asignatura: Seguridad Informática
modulo: MF0486_3 - Seguridad en equipos informáticos
sesion: S29
duracion: 3 horas de teoría
estado: preparado
tags: [SI, incidentes, respuesta]
---

# S29. Gestión y respuesta ante incidentes de seguridad

## Objetivos
- Diferenciar evento, alerta e incidente.
- Describir las fases de respuesta.
- Comprender la importancia de preservar evidencias y documentar decisiones.

## 1. Conceptos
Un **evento** es un hecho observable en un sistema. Una **alerta** indica que un evento o conjunto de eventos merece atención. Un **incidente** es una situación que compromete o amenaza la confidencialidad, integridad o disponibilidad y requiere una respuesta coordinada.

No toda alerta se confirma como incidente. La clasificación inicial evita tanto sobrerreaccionar como ignorar señales relevantes.

## 2. Preparación
Antes de que ocurra un incidente deben existir:
- Roles y responsables definidos.
- Canales de comunicación alternativos.
- Inventario de activos y dependencias.
- Procedimientos de escalado.
- Copias de seguridad verificadas.
- Herramientas y permisos para investigar.
- Criterios de severidad y comunicación.

La preparación reduce improvisación y facilita actuar con rapidez.

## 3. Detección y análisis
Recopilar información suficiente para responder: qué activo está afectado, cuándo comenzó, qué indicios existen, qué cuentas o datos pueden estar implicados y si la actividad continúa.

Validar la alerta con fuentes adicionales. Evitar conclusiones basadas únicamente en una captura o un indicador aislado. Registrar hipótesis, evidencias y nivel de confianza.

## 4. Contención
El objetivo es limitar el alcance sin destruir información necesaria. Medidas posibles: aislar un equipo de la red, deshabilitar temporalmente una cuenta, bloquear una comunicación o retirar un servicio expuesto.

La contención debe considerar impacto empresarial y autorización. Desconectar un servidor crítico puede detener el ataque, pero también interrumpir un servicio esencial. Las decisiones y su justificación deben quedar documentadas.

## 5. Erradicación y recuperación
**Erradicación:** eliminar la causa, como malware, cuentas no autorizadas, configuraciones inseguras o vulnerabilidades explotadas.

**Recuperación:** restaurar servicios de forma controlada, aplicar actualizaciones, cambiar credenciales, comprobar integridad y mantener vigilancia reforzada. No debe restaurarse un sistema sin verificar que la causa se ha corregido.

## 6. Evidencias y cadena de custodia
La evidencia debe conservarse de forma íntegra y trazable. Registrar quién la obtuvo, cuándo, de qué sistema, mediante qué procedimiento y dónde se almacenó. Limitar accesos y evitar modificaciones.

En una investigación técnica, preservar evidencias puede entrar en tensión con la necesidad de contener rápidamente. El procedimiento debe indicar cómo equilibrar ambas necesidades y cuándo solicitar apoyo especializado.

## 7. Comunicación
Informar a las personas adecuadas según el plan: responsables técnicos, dirección, responsables de privacidad, proveedores y, cuando corresponda, autoridades o personas afectadas. Comunicar hechos confirmados, impacto conocido, medidas adoptadas y próximos pasos. Evitar especulaciones y proteger información sensible.

## 8. Lecciones aprendidas
Tras recuperar el servicio:
1. Construir una cronología.
2. Identificar causa y factores contribuyentes.
3. Evaluar eficacia de detección y respuesta.
4. Determinar mejoras técnicas y organizativas.
5. Asignar responsables y plazos.
6. Actualizar procedimientos y formación.

El objetivo no es buscar culpables, sino reducir la probabilidad y el impacto de recurrencia.

## 9. Indicadores de compromiso
Un indicador de compromiso (IOC) puede ser una dirección IP, dominio, hash de archivo, nombre de proceso o patrón de actividad asociado a una amenaza. Un IOC aislado no demuestra necesariamente compromiso: puede estar obsoleto, compartido o ser legítimo en otro contexto.

## Resumen
La respuesta se organiza en preparación, detección/análisis, contención, erradicación, recuperación y aprendizaje. La coordinación, documentación y preservación de evidencias son esenciales.

## Preguntas de repaso
1. Diferencia evento, alerta e incidente.
2. ¿Qué se pretende conseguir con la contención?
3. ¿Por qué no debe recuperarse un sistema antes de corregir la causa?
4. ¿Qué datos se documentan para mantener trazabilidad de una evidencia?
5. ¿Qué debe incluir una revisión posterior al incidente?
