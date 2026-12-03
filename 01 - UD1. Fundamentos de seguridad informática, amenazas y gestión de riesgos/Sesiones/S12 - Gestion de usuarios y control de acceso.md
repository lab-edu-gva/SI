# S12 – Gestión de usuarios y control de acceso

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque de trabajo:** Protección lógica de sistemas  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Diferenciar identificación, autenticación y autorización.
- Comprender el principio de mínimo privilegio.
- Conocer modelos habituales de control de acceso.
- Identificar riesgos derivados de cuentas y permisos incorrectos.
- Diseñar una estructura básica de usuarios y permisos.

## 2. Identificación, autenticación y autorización

Son conceptos relacionados, pero diferentes.

### 2.1. Identificación

El usuario indica quién dice ser.

Ejemplo: escribe su nombre de usuario `marta.garcia`.

### 2.2. Autenticación

El sistema comprueba que realmente es esa persona.

Ejemplos:

- Contraseña.
- Código temporal.
- Llave de seguridad.
- Huella dactilar.
- Certificado digital.

### 2.3. Autorización

Una vez autenticado, el sistema determina qué puede hacer.

Ejemplo: Marta puede consultar facturas, pero no modificar la configuración del servidor.

**Idea clave:** identificarse es decir quién eres; autenticarse es demostrarlo; autorizarse es disponer de permisos para realizar una acción.

## 3. Cuentas de usuario

Una cuenta permite asociar acciones y permisos a una identidad.

Tipos habituales:

- **Cuenta estándar:** para el trabajo cotidiano.
- **Cuenta administrativa:** permite realizar tareas privilegiadas.
- **Cuenta de servicio:** utilizada por aplicaciones o servicios.
- **Cuenta temporal o de invitado:** acceso limitado y controlado.
- **Cuenta deshabilitada:** identidad que se conserva, pero no puede iniciar sesión.

Las cuentas deben ser individuales siempre que sea posible. Compartir una cuenta dificulta saber quién ha realizado una acción y aumenta el riesgo de uso indebido.

## 4. Principio de mínimo privilegio

Cada usuario debe disponer únicamente de los permisos necesarios para realizar sus funciones.

Ejemplo en una asesoría:

- Recepción: consultar datos de contacto y gestionar citas.
- Contabilidad: acceder a documentación contable.
- Recursos humanos: consultar información laboral.
- Administrador de sistemas: administrar equipos y servicios.

No todos necesitan acceso a toda la información.

El mínimo privilegio reduce los daños que puede provocar una cuenta comprometida o un error humano.

## 5. Modelos de control de acceso

### 5.1. DAC – Control de acceso discrecional

El propietario de un recurso puede decidir quién accede y qué permisos concede, dentro de las reglas del sistema.

Ejemplo: el propietario de una carpeta comparte su contenido con determinados usuarios.

### 5.2. MAC – Control de acceso obligatorio

El acceso se determina mediante una política central y etiquetas o niveles de seguridad. Los usuarios no pueden cambiar libremente esas reglas.

Ejemplo: un sistema con información clasificada en niveles y usuarios con autorizaciones asociadas.

### 5.3. RBAC – Control de acceso basado en roles

Los permisos se asignan a roles y los usuarios reciben uno o varios roles.

Ejemplo:

- Rol Administración: gestionar facturas.
- Rol Recursos Humanos: gestionar expedientes laborales.
- Rol Sistemas: administrar infraestructura.

RBAC facilita la administración cuando existen muchos usuarios con funciones similares.

## 6. Gestión del ciclo de vida de las cuentas

Las cuentas deben gestionarse durante toda su vida.

### Alta

- Solicitud autorizada.
- Identidad individual.
- Asignación de permisos necesarios.
- Entrega segura de credenciales.
- Registro de la creación.

### Modificación

Cuando cambian las funciones de una persona, sus permisos deben revisarse. No conviene acumular permisos antiguos que ya no necesita.

### Baja

Cuando termina la relación laboral o deja de necesitar acceso:

- Deshabilitar o retirar la cuenta según el procedimiento.
- Revocar sesiones, tokens y credenciales cuando corresponda.
- Retirar accesos remotos.
- Recuperar dispositivos y medios.
- Conservar registros conforme a las necesidades y obligaciones aplicables.

## 7. Autenticación multifactor

La autenticación multifactor utiliza dos o más factores de categorías diferentes:

- **Conocimiento:** algo que sabes, como una contraseña.
- **Posesión:** algo que tienes, como una llave de seguridad.
- **Inherencia:** algo que eres, como una característica biométrica.

Dos contraseñas no constituyen dos factores diferentes: ambas pertenecen a la categoría de conocimiento.

La autenticación multifactor reduce el riesgo de que una contraseña robada sea suficiente para acceder a una cuenta.

## 8. Ejemplo guiado

Una empresa tiene cuatro departamentos: Dirección, Administración, Ventas y Sistemas.

Se propone crear roles:

| Rol | Accesos necesarios |
|---|---|
| Dirección | Informes generales y documentación directiva |
| Administración | Facturas y documentación administrativa |
| Ventas | Clientes y oportunidades comerciales |
| Sistemas | Configuración técnica y administración |

Cada trabajador recibe el rol correspondiente a sus funciones. Los accesos excepcionales deben justificarse, aprobarse y revisarse.

## 9. Actividades

### Actividad 1. Conceptos

Explica la diferencia entre:

1. Identificación y autenticación.
2. Autenticación y autorización.
3. Cuenta estándar y cuenta administrativa.
4. DAC y RBAC.
5. Factor de conocimiento y factor de posesión.

### Actividad 2. Diseña los permisos

Una empresa tiene estos trabajadores:

- Dos personas de administración.
- Tres personas de ventas.
- Una persona de recursos humanos.
- Un administrador de sistemas.
- Un gerente.

Los recursos son: facturas, clientes, nóminas, informes de dirección y configuración de servidores.

Diseña una tabla de roles y permisos. Aplica el principio de mínimo privilegio y justifica los accesos.

### Actividad 3. Revisión de cuentas

Un trabajador cambia de Ventas a Administración, pero conserva todos sus permisos anteriores.

Explica:

- Qué problema existe.
- Qué debería hacer la empresa.
- Qué riesgos puede generar mantener permisos innecesarios.
- Cómo documentarías el cambio.
