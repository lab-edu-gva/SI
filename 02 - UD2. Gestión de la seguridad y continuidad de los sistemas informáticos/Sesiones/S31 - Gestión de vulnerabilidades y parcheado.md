---
asignatura: Seguridad Informática
modulo: MF0486_3
sesion: S31
duracion: 3 horas de teoría
estado: preparado
tags: [SI, vulnerabilidades, parcheado]
---

# S31. Gestión de vulnerabilidades y parcheado

## Objetivos
- Diferenciar amenaza, vulnerabilidad, riesgo y exposición.
- Explicar el ciclo de gestión de vulnerabilidades.
- Priorizar actualizaciones según riesgo y contexto.

## 1. Conceptos básicos
Una **vulnerabilidad** es una debilidad que puede ser aprovechada para afectar a un activo. Una **amenaza** es una circunstancia o agente capaz de causar daño. El **riesgo** combina la posibilidad de que ocurra un evento y sus consecuencias. La **exposición** describe cuánto puede alcanzarse o afectarse un activo.

Un sistema vulnerable no siempre está expuesto de la misma manera. Un servicio accesible desde Internet puede tener mayor exposición que el mismo servicio aislado en una red controlada.

## 2. Ciclo de gestión
1. Mantener inventario de equipos, sistemas, aplicaciones y versiones.
2. Identificar vulnerabilidades mediante avisos de fabricantes, herramientas autorizadas y revisiones.
3. Validar que el hallazgo afecta al activo y no es un falso positivo.
4. Evaluar criticidad, exposición, impacto y controles existentes.
5. Planificar mitigación o corrección.
6. Aplicar cambios de forma controlada.
7. Verificar la corrección y documentar el resultado.

## 3. Priorización
La puntuación técnica ayuda a comparar vulnerabilidades, pero no sustituye al contexto. Deben considerarse: existencia de explotación conocida, disponibilidad desde redes externas, criticidad del activo, sensibilidad de los datos, facilidad de mitigación y consecuencias de indisponibilidad.

Una vulnerabilidad de puntuación alta en un equipo aislado puede requerir una prioridad distinta de otra algo menor en un servidor expuesto que presta un servicio crítico.

## 4. Gestión de parches
Un parche corrige errores o vulnerabilidades; una actualización puede incluir mejoras funcionales y de seguridad. Antes de desplegar:
- comprobar origen y autenticidad;
- revisar notas y requisitos;
- probar en un entorno representativo;
- preparar copia y reversión;
- acordar ventana de mantenimiento;
- comunicar posibles interrupciones.

Después, verificar versión, funcionamiento y registros. No basta con que el instalador indique “correcto”.

## 5. Mitigación temporal
Si no puede parchearse inmediatamente, se pueden reducir exposición y probabilidad: deshabilitar funciones innecesarias, limitar acceso mediante reglas, segmentar, reforzar monitorización o aplicar una configuración recomendada. La mitigación no equivale a eliminar la vulnerabilidad y debe tener responsable y fecha de revisión.

## 6. Gestión de excepciones
Una excepción debe justificar el motivo, el riesgo aceptado, las medidas compensatorias, el responsable y la fecha de caducidad. Las excepciones indefinidas convierten una decisión temporal en una debilidad permanente.

## 7. Errores frecuentes
- Actualizar sin inventario ni pruebas.
- Ignorar activos antiguos o fuera de soporte.
- Confiar únicamente en una puntuación.
- No verificar la corrección.
- Dejar excepciones sin revisar.
- Descargar parches desde fuentes no oficiales.

## Resumen
La gestión de vulnerabilidades es un proceso continuo: inventariar, identificar, validar, priorizar, corregir o mitigar y verificar. El parcheado debe ser seguro y controlado.

## Preguntas de repaso
1. Diferencia amenaza, vulnerabilidad y riesgo.
2. ¿Por qué la puntuación técnica no basta para priorizar?
3. Enumera cuatro pasos previos a desplegar un parche.
4. ¿Qué debe documentarse en una excepción?
5. ¿Cómo comprobarías que una actualización corrigió el problema?
