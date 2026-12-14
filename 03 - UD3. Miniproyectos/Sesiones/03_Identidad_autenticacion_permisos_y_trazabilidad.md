---
modulo: MF0486_3
titulo: Identidad, autenticación, permisos y trazabilidad
tipo: material-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# 3. Identidad, autenticación, permisos y trazabilidad

## 3.1. Identificación, autenticación y autorización

Son tres procesos distintos que suelen confundirse:

- **Identificación:** el usuario declara quién es. Por ejemplo, introduce el nombre de usuario.
- **Autenticación:** el sistema comprueba que realmente es quien dice ser.
- **Autorización:** el sistema determina qué acciones puede realizar una vez autenticado.

Ejemplo: una persona introduce `maria.perez`; después confirma su identidad mediante contraseña y un segundo factor; finalmente el sistema permite consultar documentos de su departamento, pero no administrar servidores.

La autenticación correcta no implica que el usuario deba tener acceso a todos los recursos. La autorización se aplica después y debe limitarse al trabajo necesario.

## 3.2. Factores de autenticación

Los factores se agrupan en:

1. Algo que sabes: contraseña, PIN o frase secreta.
2. Algo que tienes: teléfono, llave de seguridad o tarjeta criptográfica.
3. Algo que eres: rasgo biométrico, como huella o rostro.

La autenticación multifactor (MFA) combina factores de categorías diferentes. Dos contraseñas no son dos factores distintos: ambas pertenecen a «algo que sabes».

MFA reduce el riesgo de que una contraseña robada sea suficiente para acceder. No elimina todos los ataques: pueden existir phishing en tiempo real, robo de sesión, fatiga de notificaciones o compromiso del dispositivo.

## 3.3. Contraseñas robustas y gestores

Una contraseña robusta debe ser difícil de adivinar y no reutilizarse en distintos servicios. La longitud suele aportar más resistencia que añadir símbolos de forma predecible. Las frases de contraseña largas y aleatorias son útiles.

Errores frecuentes:
- Reutilizar la misma contraseña.
- Usar datos personales o patrones conocidos.
- Compartir credenciales.
- Guardarlas en documentos sin protección.
- Enviarlas por correo o mensajería.
- Mantener cuentas antiguas activas.

Un gestor de contraseñas permite generar, almacenar y completar credenciales únicas. Debe protegerse con una contraseña maestra robusta y MFA cuando esté disponible. La contraseña maestra no debe reutilizarse en otros servicios.

## 3.4. Almacenamiento seguro de contraseñas

Los sistemas no deberían guardar contraseñas en texto claro. Deben almacenar verificadores derivados mediante funciones de hash específicas para contraseñas, con sal individual y parámetros adecuados. Entre los algoritmos diseñados para este propósito se encuentran Argon2id, bcrypt y scrypt.

Un hash no es cifrado: no se «descifra» para recuperar la contraseña. Durante el inicio de sesión, el sistema calcula el verificador de la contraseña introducida y lo compara con el almacenado.

La sal evita que dos usuarios con la misma contraseña tengan necesariamente el mismo resultado y dificulta el uso directo de tablas precalculadas. Los parámetros de coste hacen más caro probar grandes cantidades de contraseñas.

## 3.5. Gestión de cuentas

Cada persona debe disponer de una cuenta individual. Las cuentas compartidas dificultan saber quién realizó una acción. Las cuentas genéricas solo deben utilizarse cuando exista una necesidad justificada y controles compensatorios.

El ciclo de vida de una cuenta comprende:
1. Solicitud y aprobación.
2. Alta con permisos mínimos.
3. Uso y revisión.
4. Modificación cuando cambian las funciones.
5. Bloqueo o baja al finalizar la relación.
6. Conservación de registros según las necesidades y obligaciones aplicables.

Las cuentas de servicio también necesitan responsable, finalidad, permisos limitados y credenciales gestionadas.

## 3.6. Principio de mínimo privilegio y necesidad de conocer

El mínimo privilegio establece que cada usuario, proceso o servicio debe disponer únicamente de los permisos imprescindibles. La necesidad de conocer limita el acceso a la información necesaria para una tarea concreta.

No es recomendable que todo el personal tenga permisos de administrador «por comodidad». Un malware ejecutado desde una cuenta con privilegios elevados puede causar más daño que si se ejecuta con una cuenta limitada.

Conviene separar:
- Cuenta ordinaria para trabajo diario.
- Cuenta administrativa para tareas de mantenimiento.
- Cuenta de servicio para procesos automáticos.

## 3.7. Permisos y modelos de control de acceso

Los sistemas operativos permiten definir permisos sobre archivos, carpetas, procesos y recursos.

Modelos habituales:
- DAC (control discrecional): el propietario o un sujeto autorizado puede gestionar permisos.
- MAC (control obligatorio): las decisiones se basan en etiquetas y políticas centralizadas.
- RBAC (control basado en roles): los permisos se asignan a roles y los usuarios reciben esos roles.
- ABAC (control basado en atributos): se decide según atributos del usuario, recurso, acción y contexto.

RBAC resulta práctico en organizaciones: el rol «administración» puede consultar facturas, mientras que «ventas» accede a clientes y pedidos. Hay que evitar que los roles acumulen permisos innecesarios.

## 3.8. Permisos en Linux y Windows

En Linux, los permisos clásicos distinguen propietario, grupo y otros, con lectura (`r`), escritura (`w`) y ejecución (`x`). En directorios, la ejecución permite atravesar o acceder a sus entradas, por lo que su significado no es idéntico al de un archivo ejecutable.

El comando `ls -l` permite consultar permisos. `chmod` modifica permisos y `chown` cambia propietario. El uso de `sudo` permite ejecutar tareas con privilegios elevados, pero debe limitarse a acciones justificadas.

En Windows se utilizan permisos NTFS, como lectura, escritura, modificación y control total. Los permisos pueden heredarse desde carpetas superiores. La combinación de permisos directos y heredados puede generar resultados poco intuitivos, por lo que deben revisarse las opciones avanzadas.

## 3.9. Segregación de funciones

La segregación de funciones evita que una sola persona controle todas las fases de una operación crítica. Por ejemplo, quien solicita un pago no debería ser necesariamente quien lo aprueba y ejecuta.

En informática puede aplicarse separando administración de sistemas, aprobación de accesos y auditoría. Reduce errores, abusos y conflictos de interés.

## 3.10. Registro y trazabilidad

Los registros o logs documentan acontecimientos: inicios de sesión, cambios de permisos, errores, accesos a recursos y operaciones administrativas.

Un registro útil suele incluir fecha y hora, origen, usuario o proceso, acción, recurso afectado y resultado. Los relojes deben estar sincronizados para poder reconstruir secuencias.

Los registros deben protegerse frente a modificación y borrado no autorizado, limitar su acceso y conservarse durante el periodo establecido. Registrar todo sin criterio puede producir demasiado ruido y dificultar la detección.

## 3.11. Auditoría de cuentas y permisos

Una revisión periódica debe buscar:
- Cuentas sin propietario.
- Usuarios que ya no pertenecen a la organización.
- Cuentas inactivas.
- Administradores innecesarios.
- Permisos heredados incorrectos.
- Cuentas de servicio con privilegios excesivos.
- Ausencia de MFA en accesos críticos.
- Registros desactivados o incompletos.

La revisión debe generar evidencias: fecha, sistemas revisados, hallazgos, responsable y acciones correctoras.

## Caso guiado

Una empresa tiene diez trabajadores. Todos utilizan la misma cuenta para acceder a una carpeta compartida y tres personas conocen la contraseña de administrador. Cuando desaparece un documento nadie puede determinar quién lo eliminó.

Diseña una solución que incluya cuentas individuales, grupos, permisos por función, administración separada y registros. Justifica cómo mejora la seguridad y la trazabilidad.

## Resumen

La identificación declara una identidad, la autenticación la verifica y la autorización limita las acciones. Las cuentas individuales, MFA, mínimo privilegio, roles y registros permiten controlar el acceso y reconstruir lo ocurrido.

## Autoevaluación

1. ¿En qué se diferencian autenticación y autorización?
2. ¿Qué dos factores distintos pueden formar MFA?
3. ¿Por qué un hash no es cifrado?
4. ¿Qué función cumple la sal?
5. ¿Qué problema generan las cuentas compartidas?
6. ¿Qué establece el mínimo privilegio?
7. ¿En qué consiste RBAC?
8. ¿Qué diferencia hay entre permisos de archivo y de directorio en Linux?
9. ¿Para qué sirve la segregación de funciones?
10. ¿Qué datos debería contener un registro de acceso?
