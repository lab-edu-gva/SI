---
asignatura: Seguridad Informática
modulo: MF0486_3 - Seguridad en equipos informáticos
sesion: S28
duracion: 3 horas de teoría
estado: preparado
tags: [SI, logs, monitorizacion, eventos]
---

# S28. Registros, monitorización y correlación de eventos

## Objetivos
- Explicar la utilidad de los registros de seguridad.
- Reconocer fuentes habituales y criterios de conservación.
- Comprender la correlación de eventos y sus limitaciones.

## 1. Qué es un registro
Un registro (*log*) es una anotación de un evento ocurrido en un sistema o aplicación. Puede documentar inicios de sesión, cambios de configuración, errores, conexiones, ejecución de procesos o acceso a datos.

Los registros permiten detectar actividad, reconstruir una secuencia, investigar incidentes y comprobar el cumplimiento de procedimientos. No son útiles si están incompletos, desordenados, manipulables o no se revisan.

## 2. Fuentes de eventos
- Sistemas operativos: autenticaciones, privilegios, servicios y errores.
- Aplicaciones: acceso a funciones, cambios y operaciones relevantes.
- Cortafuegos y routers: conexiones permitidas o denegadas.
- IDS/IPS: alertas y evidencia de tráfico.
- Servidores web y bases de datos: solicitudes y operaciones.
- Sistemas de identidad: altas, bajas, cambios de permisos y MFA.

Cada fuente ofrece una parte de la historia. Correlacionarlas ayuda a comprender qué ocurrió antes y después de un evento.

## 3. Campos importantes
Un evento bien formado puede incluir:
- Marca temporal y zona horaria.
- Sistema que lo genera.
- Identidad o cuenta implicada.
- Origen y destino, cuando proceda.
- Acción realizada y resultado.
- Nivel de severidad.
- Identificador que permita relacionarlo con otros eventos.

La sincronización horaria es esencial. Si los equipos tienen relojes distintos, una secuencia puede parecer imposible o quedar mal reconstruida.

## 4. Centralización
Enviar registros a un servidor central reduce la dependencia del equipo que los genera y facilita búsquedas. El sistema central debe protegerse con autenticación, permisos mínimos, cifrado en tránsito y controles de integridad.

La centralización no garantiza por sí sola que los registros sean fiables: un equipo comprometido puede generar eventos falsos o dejar de enviarlos. Conviene monitorizar también la ausencia inesperada de registros.

## 5. SIEM y correlación
Un SIEM (*Security Information and Event Management*) reúne, normaliza y analiza eventos de múltiples fuentes. Puede aplicar reglas, búsquedas y correlaciones para generar alertas.

Ejemplo conceptual: numerosos fallos de autenticación en una cuenta, seguidos de un inicio correcto y después acceso a un recurso sensible. Cada evento aislado podría ser legítimo; la secuencia aumenta la sospecha.

La correlación depende de reglas, calidad de datos y contexto. Una alerta automática debe investigarse y validarse.

## 6. Priorización
La prioridad debe considerar:
- Criticidad del activo.
- Sensibilidad de los datos.
- Probabilidad de que la actividad sea maliciosa.
- Alcance y duración.
- Existencia de controles compensatorios.

No todas las alertas de alta severidad técnica implican el mismo riesgo empresarial. La clasificación debe documentar criterios y responsables.

## 7. Conservación y privacidad
Definir qué se registra, quién puede consultarlo, cuánto tiempo se conserva y cómo se elimina. Evitar registrar contraseñas, tokens, datos personales innecesarios o contenido sensible. La conservación debe responder a necesidades de seguridad, obligaciones aplicables y políticas internas.

## 8. Buenas prácticas
- Sincronizar relojes mediante una fuente fiable.
- Proteger registros contra acceso y modificación no autorizados.
- Revisar periódicamente cobertura y alertas.
- Establecer responsables y tiempos de respuesta.
- Probar que los registros se pueden recuperar.
- Documentar cambios en reglas de correlación.

## Resumen
Los registros son evidencia técnica. Su valor depende de calidad, contexto, sincronización, protección y revisión. La correlación permite detectar patrones, pero no reemplaza la investigación.

## Preguntas de repaso
1. ¿Por qué es importante sincronizar los relojes?
2. Nombra cuatro fuentes distintas de eventos de seguridad.
3. ¿Qué es la correlación y qué ventaja ofrece?
4. ¿Por qué debe monitorizarse la ausencia de registros?
5. ¿Qué información no debería registrarse indiscriminadamente?
