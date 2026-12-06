---
asignatura: Seguridad Informática
modulo: MF0486_3
sesion: S34
duracion: 3 horas de teoría
estado: preparado
tags: [SI, identidad, permisos, acceso]
---

# S34. Control de acceso y gestión de identidades

## Objetivos
- Diferenciar identificación, autenticación y autorización.
- Comparar modelos de control de acceso.
- Aplicar mínimo privilegio y separación de funciones.

## 1. Identidad y acceso
**Identificación** es declarar quién se es; **autenticación** verifica esa declaración; **autorización** determina qué acciones se permiten. La auditoría registra qué se hizo y con qué identidad.

Una autenticación correcta no debe conceder automáticamente permisos amplios. Las decisiones de autorización deben depender de la función, el recurso y el contexto.

## 2. Factores de autenticación
- Conocimiento: contraseña o PIN.
- Posesión: dispositivo o llave.
- Inherencia: característica biométrica.

Usar dos contraseñas no equivale a MFA, porque pertenecen al mismo tipo de factor. Los factores deben ser distintos y los mecanismos de recuperación también deben protegerse.

## 3. Modelos de control de acceso
- **DAC:** el propietario del recurso puede conceder permisos.
- **MAC:** una política central y etiquetas de seguridad determinan acceso.
- **RBAC:** permisos asociados a roles; usuarios reciben roles.
- **ABAC:** decisiones según atributos del usuario, recurso, acción y contexto.

RBAC facilita administrar organizaciones con funciones repetidas. ABAC permite decisiones más contextuales, pero exige definir y mantener atributos y políticas.

## 4. Principios
**Mínimo privilegio:** conceder solo lo necesario.  
**Necesidad de conocer:** permitir acceso a información requerida para la tarea.  
**Separación de funciones:** evitar que una sola persona controle todas las etapas sensibles.  
**Denegación por defecto:** si no existe permiso explícito, se deniega.

## 5. Ciclo de vida de cuentas
Alta con aprobación y rol adecuado; cambios cuando cambia la función; revisión periódica; baja inmediata cuando termina la relación. Las cuentas compartidas dificultan atribución y deben evitarse salvo necesidad controlada.

Las cuentas de servicio requieren propietario, propósito, permisos limitados, gestión de secretos y revisión. No deben utilizar contraseñas personales ni permisos administrativos por comodidad.

## 6. Contraseñas y sesiones
Usar contraseñas únicas, gestores y MFA cuando esté disponible. Los sistemas deben almacenar contraseñas mediante funciones de derivación adecuadas con sal, nunca en texto claro. Las sesiones deben expirar según riesgo, proteger tokens y permitir revocación.

## 7. Revisión y auditoría
Revisar cuentas inactivas, privilegios elevados, grupos, permisos heredados y accesos de terceros. Registrar cambios administrativos y accesos sensibles. Una revisión debe producir acciones concretas, responsables y fechas.

## Resumen
El control de acceso vincula identidades, autenticación, permisos y auditoría. Los roles y el mínimo privilegio reducen errores; las altas, cambios y bajas deben gestionarse durante todo el ciclo de vida.

## Preguntas de repaso
1. Diferencia autenticación y autorización.
2. ¿Por qué dos contraseñas no constituyen MFA?
3. Compara RBAC y ABAC.
4. Explica denegación por defecto.
5. ¿Qué controles aplicarías a una cuenta de servicio?
