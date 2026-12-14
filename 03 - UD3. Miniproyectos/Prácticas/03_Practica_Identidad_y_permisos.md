---
modulo: MF0486_3
jornada: 3
titulo: Diseño de usuarios, grupos y permisos
tipo: practica-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# Práctica 3. Identidad, autenticación, permisos y trazabilidad

## Objetivos

- Diseñar cuentas individuales y grupos.
- Aplicar mínimo privilegio y necesidad de conocer.
- Construir una matriz de permisos.
- Revisar evidencias de autenticación y actividad.

## Parte A. Práctica guiada: matriz de permisos

### Escenario

Una empresa tiene cuatro departamentos: Dirección, Administración, Ventas y Soporte técnico. Gestiona estas carpetas:

- `General`
- `Clientes`
- `Facturacion`
- `Personal`
- `Soporte`
- `Copias`

### Paso 1. Definir usuarios y grupos

Crea una tabla con usuarios ficticios y su departamento. No utilices nombres ni contraseñas reales.

| Usuario | Departamento | Grupo | Necesidad principal |
|---|---|---|---|

Define al menos dos usuarios por departamento.

### Paso 2. Definir permisos

Utiliza estos niveles:
- Sin acceso.
- Lectura.
- Modificación.
- Control administrativo.

Completa una matriz:

| Carpeta | Dirección | Administración | Ventas | Soporte |
|---|---|---|---|---|

Justifica los permisos. Por ejemplo, Ventas puede necesitar modificar Clientes, pero no administrar Copias.

### Paso 3. Aplicar mínimo privilegio

Revisa la matriz y responde:
- ¿Hay algún grupo con más permisos de los necesarios?
- ¿Quién puede borrar información?
- ¿Quién puede administrar los permisos?
- ¿Qué ocurriría si una cuenta de Ventas se viera comprometida?

Reduce los permisos innecesarios.

### Paso 4. Proponer MFA y cuentas administrativas

Indica qué accesos deberían exigir MFA. Diseña dos cuentas separadas para una persona técnica: una ordinaria y otra administrativa. Explica por qué no deben utilizarse indistintamente.

### Paso 5. Definir el ciclo de vida de cuentas

Redacta un procedimiento breve para:
- Alta de empleado.
- Cambio de departamento.
- Baja de empleado.
- Cuenta temporal de proveedor.
- Cuenta de servicio.

### Paso 6. Diseñar la trazabilidad

Indica qué eventos registrarías: inicios de sesión, cambios de permisos, accesos a carpetas sensibles, eliminación de archivos y acciones administrativas. Define quién puede revisar los registros y cómo se protege su integridad.

## Parte B. Ejercicio completo: centro de formación

### Enunciado

Un centro de formación dispone de Dirección, Secretaría, Docentes, Soporte y Alumnado. Gestiona estas áreas de información:
- Datos académicos.
- Matrículas y facturación.
- Recursos docentes.
- Expedientes de personal.
- Incidencias técnicas.
- Copias de seguridad.

Actualmente todos los trabajadores utilizan una cuenta común para algunos recursos. Dos docentes tienen permisos de administrador local en todos los equipos. Las cuentas de antiguos trabajadores siguen activas.

### Trabajo que debe entregarse

1. Diseña al menos 8 usuarios ficticios y 5 grupos.
2. Crea una matriz de permisos para las 6 áreas de información.
3. Justifica los permisos aplicando mínimo privilegio.
4. Identifica al menos 6 riesgos del sistema actual.
5. Propón política de MFA para accesos críticos.
6. Diseña el procedimiento de alta, cambio y baja de usuarios.
7. Define 8 eventos que deberían registrarse.
8. Presenta un plan de revisión trimestral de permisos.

### Condiciones

- No se permite asignar control total a todos los grupos.
- Toda excepción debe justificarse.
- Los usuarios deben ser individuales.
- Debe distinguirse entre administración de equipos y acceso a información.

### Entrega

PDF `Practica03_Usuarios_Permisos_Apellidos.pdf`.

## Lista de comprobación

- [ ] Ocho usuarios ficticios.
- [ ] Cinco grupos.
- [ ] Matriz completa.
- [ ] Mínimo privilegio justificado.
- [ ] Política MFA.
- [ ] Ciclo de vida de cuentas.
- [ ] Ocho eventos de auditoría.
- [ ] Revisión periódica.
