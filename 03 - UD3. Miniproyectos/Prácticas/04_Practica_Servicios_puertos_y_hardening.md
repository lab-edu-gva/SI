---
modulo: MF0486_3
jornada: 4
titulo: Inventario de servicios y bastionado de un sistema
tipo: practica-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# Práctica 4. Servicios, puertos y hardening

## Objetivos

- Identificar servicios y puertos.
- Distinguir servicios necesarios e innecesarios.
- Elaborar un plan de bastionado.
- Verificar cambios sin interrumpir servicios.

## Seguridad y alcance

La práctica se realizará exclusivamente en el equipo propio, una máquina virtual del aula o un sistema de laboratorio autorizado. No se escanearán redes externas ni equipos de terceros.

## Parte A. Práctica guiada: revisar un equipo

### Paso 1. Identificar el sistema

En Windows:
1. Abre Configuración y consulta la edición y versión del sistema.
2. Abre el Administrador de tareas.
3. Revisa los procesos y servicios.
4. No detengas servicios que no conozcas.

En Linux:
1. Abre una terminal.
2. Ejecuta `hostnamectl` para consultar información del sistema, si está disponible.
3. Ejecuta `systemctl --type=service --state=running` para listar servicios activos en sistemas con systemd.
4. No detengas servicios desconocidos.

Registra sistema operativo, versión y fecha de revisión.

### Paso 2. Consultar puertos en escucha

En Windows, abre PowerShell y ejecuta:

```powershell
Get-NetTCPConnection -State Listen
```

Para asociar procesos:

```powershell
Get-Process -Id <PID>
```

Sustituye `<PID>` por el identificador real mostrado. No escribas literalmente los signos angulares.

En Linux, puedes utilizar:

```bash
ss -tulpen
```

La disponibilidad de algunas opciones depende de los permisos y de la distribución.

Registra los puertos detectados, protocolo, proceso asociado y dirección de escucha.

### Paso 3. Interpretar resultados

Completa:

| Puerto | Protocolo | Proceso/servicio | ¿Se necesita? | Justificación |
|---:|---|---|---|---|

No concluyas que un puerto es peligroso solo por estar abierto. Averigua qué aplicación lo utiliza y para qué.

### Paso 4. Revisar actualizaciones

Consulta el estado de actualizaciones del sistema. Anota:
- Actualizaciones pendientes.
- Fecha de última actualización.
- Si el sistema sigue teniendo soporte.
- Qué precauciones tomarías antes de actualizar.

No fuerces actualizaciones ni reinicies equipos compartidos sin autorización.

### Paso 5. Elaborar una línea base de seguridad

Define al menos diez configuraciones que deberían revisarse en un equipo de trabajo: bloqueo de pantalla, cuentas, actualizaciones, firewall, cifrado, antivirus/EDR disponible, servicios, registros, copias y acceso remoto.

### Paso 6. Plan de bastionado

Para cada desviación detectada, indica:
- Estado actual.
- Estado deseado.
- Acción.
- Riesgo de aplicar el cambio.
- Prueba de verificación.
- Procedimiento de reversión.

No deshabilites servicios durante la práctica salvo que el profesor lo autorice expresamente.

## Parte B. Ejercicio completo: servidor de una empresa

### Enunciado

Una empresa utiliza un servidor Linux que ofrece:
- Página web corporativa.
- Base de datos de la aplicación.
- Acceso SSH para mantenimiento.
- Compartición de archivos.
- Tareas programadas de copia.

Se desconoce quién instaló algunos servicios. La base de datos escucha en todas las interfaces. El acceso SSH acepta contraseña desde cualquier dirección. No existe documento de configuración y no se revisan actualizaciones.

### Trabajo que debe entregarse

1. Inventario de servicios esperados.
2. Tabla de puertos y protocolos necesarios.
3. Identificación de al menos 8 debilidades o aspectos que verificar.
4. Diseño de configuración objetivo.
5. Plan de hardening ordenado por fases.
6. Política de acceso remoto.
7. Plan de actualización y reversión.
8. Lista de pruebas para validar que el servidor sigue funcionando.
9. Línea base con al menos 12 controles.

### Condiciones

- No se ejecutarán cambios en servidores reales.
- Se valorará que se identifiquen dependencias antes de deshabilitar servicios.
- Cada cambio debe tener una prueba de verificación.
- No se aceptará «cerrar todos los puertos» como solución.

### Entrega

PDF `Practica04_Hardening_Apellidos.pdf`.

## Lista de comprobación

- [ ] Sistema identificado.
- [ ] Puertos y procesos documentados.
- [ ] Servicios justificados.
- [ ] Actualizaciones revisadas.
- [ ] Línea base de 12 controles.
- [ ] Plan de hardening.
- [ ] Pruebas y reversión.
