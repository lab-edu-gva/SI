---
asignatura: Seguridad Informática
modulo: MF0486_3 - Seguridad en equipos informáticos
sesion: S26
duracion: 3 horas de teoría
estado: preparado
tags: [SI, MF0486_3, IDS, IPS]
---

# S26. Sistemas de detección y prevención de intrusiones

## Objetivos de aprendizaje
- Diferenciar IDS e IPS y explicar su ubicación habitual.
- Reconocer detección basada en firmas, anomalías y comportamiento.
- Interpretar las ventajas y limitaciones de estas tecnologías.

## 1. De los cortafuegos a la detección
Un cortafuegos aplica reglas sobre el tráfico: permite, deniega o registra conexiones según direcciones, puertos, protocolos y estado. Sin embargo, una conexión permitida puede transportar actividad maliciosa. Por ello se emplean mecanismos que observan el tráfico o los eventos del sistema y buscan indicios de ataque.

Un sistema de detección de intrusiones (IDS, *Intrusion Detection System*) identifica actividad sospechosa y genera alertas. Normalmente no bloquea por sí mismo. Un sistema de prevención de intrusiones (IPS, *Intrusion Prevention System*) puede intervenir automáticamente, por ejemplo descartando paquetes o cerrando una sesión.

## 2. IDS de red y de host
**NIDS** observa tráfico en un segmento de red mediante un puerto espejo, un TAP u otro punto de captura. Ofrece visibilidad de comunicaciones, pero puede perder tráfico cifrado o no observar segmentos fuera de su alcance.

**HIDS** recoge información del propio equipo: registros, cambios en archivos, procesos, integridad o actividad local. Puede detectar sucesos que no son visibles desde la red, aunque requiere agentes y administración en los equipos.

La ubicación determina qué se puede observar. Un sensor situado antes del cortafuegos verá un conjunto de comunicaciones distinto al situado detrás de él. Diseñar la ubicación exige conocer la arquitectura y los activos que se desean proteger.

## 3. Métodos de detección
### Detección por firmas
Compara eventos con patrones conocidos. Es eficaz frente a amenazas identificadas y suele producir alertas comprensibles. Su limitación principal es que puede no reconocer variantes nuevas o ataques modificados.

### Detección por anomalías
Construye o utiliza una referencia de comportamiento normal y alerta ante desviaciones. Puede detectar actividad desconocida, pero una variación legítima —por ejemplo, un pico de actividad por una campaña comercial— puede generar falsos positivos.

### Análisis de comportamiento
Busca secuencias o combinaciones de eventos: muchos intentos fallidos seguidos de un acceso correcto, exploración de puertos y después conexiones a servicios sensibles. El contexto suele ser más útil que una alerta aislada.

## 4. Alertas y calidad de detección
- **Verdadero positivo:** se alerta de una actividad realmente maliciosa.
- **Falso positivo:** se alerta de una actividad legítima.
- **Verdadero negativo:** la actividad legítima no genera alerta.
- **Falso negativo:** una actividad maliciosa no se detecta.

Un exceso de falsos positivos provoca fatiga de alertas. Si el personal ignora avisos por su volumen, las alertas importantes pueden pasar inadvertidas. La calibración debe equilibrar sensibilidad, cobertura y coste operativo.

## 5. IDS frente a IPS: decisión de despliegue
Un IDS fuera de línea analiza una copia del tráfico y reduce el riesgo de interrumpir comunicaciones, pero no bloquea en tiempo real. Un IPS en línea puede detener ataques, aunque una regla incorrecta puede afectar a servicios legítimos. En entornos críticos conviene probar reglas, disponer de procedimientos de reversión y medir el impacto.

## 6. Gestión de alertas
Una alerta útil debe incluir hora, origen, destino, regla o motivo, severidad y evidencia disponible. La severidad técnica no equivale automáticamente al impacto empresarial: una alerta sobre un servidor público crítico puede ser prioritaria aunque el número de eventos sea pequeño.

Proceso básico:
1. Validar que la alerta contiene datos suficientes.
2. Correlacionarla con registros de otros sistemas.
3. Estimar alcance e impacto.
4. Escalar según el procedimiento establecido.
5. Documentar decisión y resultado.

## 7. Límites y buenas prácticas
IDS/IPS no sustituye al parcheado, al control de acceso ni a las copias de seguridad. El cifrado puede limitar la inspección de contenido; las reglas desactualizadas reducen eficacia; y un sensor mal ubicado deja zonas ciegas. Deben mantenerse actualizadas las firmas, proteger los propios sensores, sincronizar relojes y revisar periódicamente cobertura y alertas.

## Resumen
IDS detecta; IPS puede prevenir. Ambos necesitan una ubicación adecuada, reglas mantenidas y análisis humano. Una alerta es una señal que debe contextualizarse, no una prueba automática de incidente.

## Preguntas de repaso
1. ¿Qué diferencia operativa existe entre IDS e IPS?
2. ¿Qué puede detectar un HIDS que un NIDS quizá no observe?
3. ¿Por qué la detección por anomalías puede producir falsos positivos?
4. Explica un riesgo de colocar un IPS en línea.
5. ¿Qué datos mínimos debería contener una alerta?
