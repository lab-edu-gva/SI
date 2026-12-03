# S22 – Actualizaciones, parches y configuración segura

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque:** Robustecimiento y mantenimiento seguro  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Comprender qué es una vulnerabilidad y cómo se corrige.
- Diferenciar actualización, parche y versión.
- Conocer el ciclo de gestión de parches.
- Reconocer riesgos de utilizar software sin soporte.
- Planificar actualizaciones sin interrumpir innecesariamente la actividad.

## 2. Vulnerabilidades y parches

Una vulnerabilidad es una debilidad que puede permitir que se comprometa la confidencialidad, integridad o disponibilidad de un sistema.

Cuando un fabricante corrige una vulnerabilidad puede publicar un parche o actualización.

- **Parche:** corrección concreta de un defecto o vulnerabilidad.
- **Actualización:** conjunto de cambios que puede incluir correcciones, mejoras y ajustes.
- **Actualización de versión:** cambio a una versión nueva del producto.
- **Fin de soporte:** momento a partir del cual el fabricante deja de proporcionar mantenimiento o correcciones, según las condiciones anunciadas.

Mantener software sin soporte aumenta el riesgo porque pueden aparecer vulnerabilidades para las que ya no se publiquen correcciones.

## 3. ¿Por qué no actualizar sin planificación?

Las actualizaciones son necesarias, pero pueden introducir:
- Incompatibilidades.
- Cambios de configuración.
- Reinicios.
- Interrupciones de servicio.
- Errores inesperados.

Por ello, en sistemas importantes se debe planificar, probar y documentar el proceso.

## 4. Ciclo de gestión de parches

1. **Inventariar:** conocer sistemas, aplicaciones y versiones.
2. **Recibir información:** consultar avisos de fabricantes y fuentes de confianza.
3. **Evaluar:** analizar gravedad, exposición y relevancia para la organización.
4. **Priorizar:** determinar qué debe corregirse primero.
5. **Probar:** validar la actualización en un entorno controlado cuando sea posible.
6. **Respaldar:** comprobar que existen copias y procedimientos de recuperación adecuados.
7. **Implantar:** aplicar el parche siguiendo una ventana de mantenimiento.
8. **Verificar:** comprobar versión, funcionamiento y registros.
9. **Documentar:** conservar evidencias del cambio y sus resultados.

Las vulnerabilidades críticas y explotadas activamente pueden requerir una actuación urgente, con controles de riesgo apropiados.

## 5. Priorización

No basta con ordenar actualizaciones por fecha. Deben valorarse:
- Gravedad técnica.
- Existencia de explotación conocida.
- Exposición del sistema.
- Importancia del activo.
- Posibilidad de acceso remoto.
- Disponibilidad de medidas compensatorias.
- Impacto operativo de actualizar.

Una vulnerabilidad en un servidor público crítico puede requerir más prioridad que otra en un equipo aislado y de bajo impacto, aunque ambas deban gestionarse.

## 6. Fuentes de información

Consultar:
- Avisos oficiales del fabricante.
- Boletines de seguridad.
- Bases de datos de vulnerabilidades como CVE y NVD.
- Avisos y guías del CCN-CERT.
- Información del proveedor de la aplicación.

Un identificador CVE permite referirse a una vulnerabilidad concreta, pero no indica por sí solo el riesgo real para una organización. Es necesario analizar el contexto.

## 7. Software sin soporte

Utilizar sistemas operativos o aplicaciones sin soporte puede impedir recibir correcciones de seguridad.

Opciones:
- Actualizar a una versión mantenida.
- Sustituir la aplicación.
- Aislar temporalmente el sistema.
- Restringir sus comunicaciones.
- Aplicar controles compensatorios mientras se planifica la sustitución.

El aislamiento temporal no convierte un sistema obsoleto en seguro. Debe existir un plan de retirada o migración.

## 8. Ejemplo guiado

Una empresa utiliza un servidor web con una versión antigua del sistema operativo. El fabricante ha publicado una actualización de seguridad.

Antes de aplicarla, el administrador:
1. Comprueba qué equipos están afectados.
2. Revisa el aviso del fabricante.
3. Evalúa la exposición del servidor.
4. Comprueba las copias y el procedimiento de recuperación.
5. Prueba la actualización en un entorno de ensayo.
6. Programa la intervención.
7. Actualiza y verifica el servicio.
8. Documenta el resultado.

## 9. Actividades

### Actividad 1. Ordena el proceso

Ordena las fases de gestión de parches descritas en el apartado 4 y explica por qué no conviene saltarse la verificación.

### Actividad 2. Priorización

Una organización tiene:
- Un servidor web público con una vulnerabilidad crítica.
- Un portátil aislado con una actualización menor.
- Un servidor interno con una vulnerabilidad alta.
- Un equipo con un sistema operativo sin soporte.

Ordena las actuaciones y justifica qué información adicional necesitarías.

### Actividad 3. Plan de mantenimiento

Redacta un procedimiento breve para actualizar los equipos de una pequeña empresa. Incluye responsables, pruebas, copias, ventana de mantenimiento, verificación y documentación.
