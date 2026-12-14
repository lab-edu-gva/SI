---
modulo: MF0486_3
jornada: 7
titulo: Auditoría integral y elaboración de informe técnico
tipo: practica-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# Práctica 7. Auditoría integral e informe técnico

## Objetivos

- Planificar una auditoría autorizada.
- Recopilar y clasificar evidencias.
- Redactar hallazgos reproducibles.
- Priorizar acciones y elaborar un informe profesional.

## Parte A. Práctica guiada: auditar un sistema ficticio

### Escenario

Se recibe autorización para revisar un servidor de laboratorio propiedad del centro. Para esta práctica se trabajará primero con los datos simulados que aparecen a continuación. No se realizarán pruebas sobre equipos externos.

Datos observados:
- Sistema operativo con actualizaciones pendientes.
- Dos cuentas administrativas, una sin responsable conocido.
- Servicio SSH accesible desde toda la red del laboratorio.
- Firewall local activo, pero sin documentación.
- Registros de inicio de sesión habilitados.
- No existe evidencia reciente de restauración de copias.

### Paso 1. Definir el alcance

Redacta:
- Objetivo.
- Sistema incluido.
- Elementos excluidos.
- Pruebas permitidas.
- Responsable de autorización.
- Limitaciones.

### Paso 2. Preparar una lista de comprobación

Crea una lista con al menos diez controles: actualizaciones, cuentas, privilegios, servicios, puertos, firewall, registros, copias, acceso remoto y documentación.

### Paso 3. Registrar evidencias

Utiliza una tabla:

| ID | Control revisado | Evidencia observada | Resultado | Fecha |
|---|---|---|---|---|

No inventes evidencias. Si un dato no está disponible, indica «no comprobado» o «sin evidencia».

### Paso 4. Redactar hallazgos

Para cada hallazgo incluye:
- Título.
- Descripción.
- Activo afectado.
- Evidencia.
- Riesgo.
- Prioridad.
- Recomendación.

Ejemplo: «Cuenta administrativa sin responsable identificado». No basta con escribir «la seguridad es mala».

### Paso 5. Priorizar y planificar

Asigna prioridad crítica, alta, media o baja. Propón responsable, fecha objetivo y evidencia necesaria para cerrar cada hallazgo.

### Paso 6. Elaborar el resumen ejecutivo

Redacta un resumen de entre 150 y 200 palabras que explique la situación a una persona responsable que no sea especialista técnico.

## Parte B. Ejercicio completo: auditoría de una pyme

### Enunciado

Una pyme de 25 trabajadores utiliza:
- Un servidor de archivos.
- Un servidor de aplicaciones.
- Una base de datos.
- 25 ordenadores.
- 5 portátiles.
- Wi-Fi corporativa e invitados.
- Un firewall perimetral.
- Un NAS para copias.
- Acceso remoto para dos técnicos.

Durante una revisión inicial se recopilan estos datos:
1. No existe inventario actualizado.
2. Hay tres cuentas de antiguos trabajadores activas.
3. Dos usuarios tienen permisos administrativos sin justificación.
4. La red de invitados puede comunicarse con una impresora interna y con un servidor.
5. El acceso remoto no exige MFA.
6. El NAS está conectado permanentemente y utiliza una cuenta compartida.
7. No se ha documentado la última restauración de copias.
8. Hay reglas de firewall sin descripción.
9. Los registros se generan, pero nadie los revisa.
10. No existe procedimiento escrito de gestión de incidentes.

### Trabajo que debe entregarse

Elabora un informe técnico completo con:

1. Portada, fecha, autor y versión.
2. Resumen ejecutivo.
3. Objetivo, alcance y limitaciones.
4. Metodología de revisión.
5. Inventario de activos afectados.
6. Al menos 10 hallazgos, uno por cada dato observado.
7. Clasificación de cada hallazgo por prioridad.
8. Riesgo y posible impacto.
9. Recomendación concreta y verificable.
10. Plan de acción con responsable y fecha objetivo.
11. Evidencia necesaria para cerrar cada hallazgo.
12. Conclusión y propuesta de seguimiento.

### Condiciones

- No se debe afirmar que se ha comprobado algo que solo aparece en el escenario.
- Cada hallazgo debe estar respaldado por un dato.
- Las recomendaciones deben ser concretas.
- El informe debe ser comprensible para dirección y útil para el personal técnico.
- No se realizarán pruebas intrusivas ni escaneos fuera del alcance autorizado.

### Entrega

PDF `Practica07_Auditoria_Integral_Apellidos.pdf`.

## Lista de comprobación

- [ ] Portada y control de versión.
- [ ] Resumen ejecutivo.
- [ ] Alcance y metodología.
- [ ] Inventario.
- [ ] Diez hallazgos.
- [ ] Evidencias y prioridades.
- [ ] Recomendaciones verificables.
- [ ] Plan de acción.
- [ ] Conclusión y seguimiento.
