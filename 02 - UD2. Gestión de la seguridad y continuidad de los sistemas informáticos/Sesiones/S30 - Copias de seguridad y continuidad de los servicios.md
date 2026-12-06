---
asignatura: Seguridad Informática
modulo: MF0486_3 - Seguridad en equipos informáticos
sesion: S30
duracion: 3 horas de teoría
estado: preparado
tags: [SI, copias, continuidad, recuperacion]
---

# S30. Copias de seguridad y continuidad de los servicios

## Objetivos
- Diferenciar copia de seguridad, alta disponibilidad y continuidad.
- Interpretar RPO y RTO.
- Reconocer estrategias de copia y criterios para verificar recuperaciones.

## 1. Disponibilidad y continuidad
La disponibilidad consiste en que un sistema o información esté accesible cuando se necesita. La continuidad del negocio reúne medidas para mantener actividades esenciales durante una interrupción. La recuperación ante desastres se centra en restaurar sistemas, datos e infraestructura después de un evento grave.

Una copia de seguridad ayuda a recuperar información, pero no garantiza por sí sola que el servicio vuelva a funcionar: también pueden necesitarse aplicaciones, configuraciones, claves, equipos y procedimientos.

## 2. Copia, réplica y alta disponibilidad
- **Copia de seguridad:** versión recuperable de datos, conservada para restauración.
- **Replicación:** mantiene otra copia de datos, a menudo con poca demora.
- **Alta disponibilidad:** arquitectura que reduce interrupciones mediante redundancia y conmutación.

Una réplica puede propagar borrados o cifrado malicioso. Por ello no sustituye a copias históricas protegidas. La alta disponibilidad tampoco protege necesariamente frente a corrupción lógica o errores humanos.

## 3. RPO y RTO
**RPO (Recovery Point Objective):** cantidad máxima de pérdida de datos expresada como tiempo. Un RPO de cuatro horas significa que la organización acepta, como máximo, perder aproximadamente las últimas cuatro horas de cambios.

**RTO (Recovery Time Objective):** tiempo objetivo para recuperar el servicio. Un RTO de dos horas indica que se pretende restablecerlo en ese plazo.

Los objetivos deben derivarse del impacto de una interrupción y de las necesidades del negocio. Un RPO/RTO más exigente suele aumentar costes y complejidad.

## 4. Tipos de copia
- **Completa:** copia todo el conjunto seleccionado. Restauración sencilla, pero requiere más espacio y tiempo.
- **Incremental:** copia cambios desde la copia anterior, sea completa o incremental. Ahorra espacio, pero la restauración puede necesitar una cadena.
- **Diferencial:** copia cambios desde la última completa. La restauración suele requerir la completa y la diferencial más reciente; ocupa progresivamente más hasta la siguiente completa.

La elección depende de volumen, frecuencia, ventana disponible, capacidad y tiempo de restauración.

## 5. Regla 3-2-1 y variantes
Una pauta conocida recomienda mantener al menos tres copias de los datos, en dos tipos de soporte, con una copia fuera de la ubicación principal. Una variante añade una copia desconectada o inmutable para resistir ataques que afecten a las copias accesibles.

No es una garantía automática: hay que comprobar permisos, aislamiento, cifrado, retención y capacidad real de recuperación.

## 6. Protección de las copias
- Cifrar datos cuando corresponda y custodiar las claves por separado.
- Separar credenciales de administración de producción y copias.
- Limitar quién puede borrar o modificar respaldos.
- Mantener copias fuera del alcance de las cuentas habituales.
- Definir retención y eliminación segura.
- Monitorizar fallos y capacidad.
- Probar restauraciones periódicamente.

Una copia que nunca se ha restaurado es una hipótesis de recuperación, no una recuperación demostrada.

## 7. Plan de continuidad
El plan identifica procesos esenciales, dependencias, responsables, alternativas temporales, prioridades y comunicaciones. Debe contemplar escenarios como fallo eléctrico, ransomware, pérdida de conectividad, indisponibilidad de proveedor o daño físico.

La recuperación se realiza por prioridades: primero servicios críticos y dependencias necesarias; después los servicios de menor impacto. Las decisiones deben estar documentadas y ser conocidas por quienes tendrán que ejecutarlas.

## 8. Pruebas y mejora
Las pruebas pueden ir desde revisar un archivo restaurado hasta simular la recuperación de un servicio completo. Deben comprobar integridad, permisos, tiempos y documentación. Registrar resultados, problemas detectados y acciones correctivas.

## Resumen
Las copias protegen la posibilidad de recuperar datos; la continuidad protege la capacidad de mantener actividades. RPO define pérdida de datos aceptable y RTO define tiempo objetivo de recuperación. La restauración debe probarse.

## Preguntas de repaso
1. ¿Por qué una réplica no sustituye a una copia histórica?
2. Explica RPO y RTO con un ejemplo.
3. Compara copia incremental y diferencial.
4. ¿Qué riesgos reduce una copia desconectada o inmutable?
5. ¿Qué aspectos deben verificarse en una prueba de restauración?
