---
title: "Sesión 02 – Permisos y gestión de usuarios en Linux"
module: "MF0486_3 – Seguridad en equipos informáticos"
unit: "UD1 – Fundamentos de seguridad informática, amenazas y gestión de riesgos"
session: "S02"
duration: "3 horas"
level: "Iniciación"
environment: "Ubuntu mediante WSL 2 en Windows"
tags:
  - linux
  - ubuntu
  - permisos
  - usuarios
  - grupos
  - seguridad
---

# Sesión 02 – Permisos y gestión de usuarios en Linux

**Módulo:** MF0486_3 – Seguridad en equipos informáticos  
**Unidad:** UD1 – Fundamentos de seguridad informática, amenazas y gestión de riesgos  
**Sesión:** S02 – Permisos y gestión de usuarios  
**Duración estimada:** 3 horas  
**Nivel:** Iniciación  
**Entorno:** Ubuntu mediante WSL 2 en Windows

---

## 1. Objetivos de la sesión

Al finalizar esta sesión, el alumnado será capaz de:

- Explicar por qué Linux utiliza usuarios y grupos.
- Diferenciar entre propietario, grupo y otros usuarios.
- Interpretar los permisos de lectura, escritura y ejecución.
- Consultar los permisos de archivos y directorios.
- Modificar permisos mediante `chmod`.
- Cambiar el propietario y el grupo de un archivo mediante `chown`.
- Consultar usuarios, grupos e identificadores.
- Crear usuarios y grupos.
- Añadir usuarios a grupos.
- Comprender el funcionamiento básico de `sudo`.

## 2. Introducción: ¿por qué existen los permisos?

Imaginemos un ordenador utilizado por varias personas:

- Una persona administra el sistema.
- Otra trabaja con documentos.
- Otra solamente necesita consultar determinados archivos.

¿Deberían poder modificar todos los archivos? ¿Podría cualquier usuario borrar los documentos de otra persona?

En Linux, **los permisos permiten controlar quién puede acceder a los archivos y qué operaciones puede realizar**.

Este mecanismo es una parte fundamental de la seguridad informática.

### 2.1. Los tres tipos de usuarios respecto a un archivo

Linux distingue tres categorías:

| Categoría | Significado |
|---|---|
| Propietario (`u`) | Usuario propietario del archivo. |
| Grupo (`g`) | Usuarios pertenecientes al grupo asignado al archivo. |
| Otros (`o`) | Resto de usuarios del sistema. |

La letra `a` representa a todos: propietario, grupo y otros.

### 2.2. Los tres permisos básicos

| Permiso | Letra | Significado en un archivo |
|---|---|---|
| Lectura | `r` | Permite consultar el contenido. |
| Escritura | `w` | Permite modificar el contenido. |
| Ejecución | `x` | Permite ejecutar el archivo si es ejecutable. |
| Ninguno | `-` | No tiene ese permiso. |

**Importante:** En los directorios, los permisos tienen un significado particular:

- `r`: permite listar el contenido del directorio.
- `w`: permite crear, eliminar y renombrar entradas, normalmente junto con `x`.
- `x`: permite acceder al directorio y atravesarlo para llegar a sus elementos.

Tener permiso de lectura en un directorio no significa necesariamente que podamos abrir sus archivos.

---

## 3. Interpretar los permisos de Linux

### Ejercicio 1. Consultar los permisos de los archivos

Vamos a crear una carpeta de trabajo.

```bash
mkdir -p ~/PracticaPermisos
cd ~/PracticaPermisos
```

**Explicación línea por línea:**

- `mkdir`: crea un directorio.
- `-p`: crea los directorios necesarios y no muestra error si ya existen.
- `~`: representa el directorio personal del usuario.
- `cd`: cambia al directorio indicado.

Ahora crea un archivo:

```bash
touch documento.txt
```

Consulta sus permisos:

```bash
ls -l
```

Podrías obtener una salida parecida a esta:

```text
-rw-r--r-- 1 alumno alumno 0 dic 11 10:00 documento.txt
```

Vamos a interpretar la primera parte:

```text
-rw-r--r--
```

Se divide en cuatro partes:

```text
- | rw- | r-- | r--
  |  u  |  g  |  o
```

- Primer carácter: indica el tipo de elemento.
- `rw-`: permisos del propietario.
- `r--`: permisos del grupo.
- `r--`: permisos de otros usuarios.

El primer carácter puede representar, entre otros:

| Carácter | Tipo |
|---|---|
| `-` | Archivo normal |
| `d` | Directorio |
| `l` | Enlace simbólico |

**Ejercicio de interpretación:** ¿Qué puede hacer el propietario de `documento.txt`? ¿Y los usuarios del grupo? ¿Y el resto de usuarios?

---

## 4. Modificar permisos con chmod

El comando `chmod` significa *Change Mode*.

Permite cambiar los permisos de archivos y directorios.

Existen dos formas habituales de utilizarlo:

1. Mediante letras y símbolos.
2. Mediante valores numéricos.

### 4.1. Método simbólico

La estructura general es:

```bash
chmod QUIEN OPERACION PERMISO archivo
```

Los elementos son:

| Elemento | Significado |
|---|---|
| `u` | Propietario |
| `g` | Grupo |
| `o` | Otros |
| `a` | Todos |
| `+` | Añadir permiso |
| `-` | Quitar permiso |
| `=` | Establecer exactamente los permisos |
| `r` | Lectura |
| `w` | Escritura |
| `x` | Ejecución |

### Ejercicio 2. Añadir permisos de ejecución

```bash
chmod u+x documento.txt
```

**Explicación:**

- `chmod`: modifica permisos.
- `u`: selecciona al propietario.
- `+`: añade un permiso.
- `x`: añade ejecución.

Comprueba el resultado:

```bash
ls -l documento.txt
```

Ahora el propietario tendrá permiso de ejecución.

### Ejercicio 3. Quitar permisos de escritura

```bash
chmod g-w documento.txt
```

**Explicación:**

- `g`: selecciona el grupo.
- `-w`: quita el permiso de escritura.

Comprueba:

```bash
ls -l documento.txt
```

### Ejercicio 4. Establecer permisos concretos

```bash
chmod o= documento.txt
```

**Explicación:**

- `o`: selecciona otros usuarios.
- `=`: establece exactamente los permisos indicados.
- No se indica ningún permiso después del símbolo `=`, por lo que se retiran todos los permisos de otros usuarios.

Comprueba:

```bash
ls -l documento.txt
```

### Ejercicio 5. Modificar permisos de todos

```bash
chmod a+r documento.txt
```

Añade permiso de lectura para propietario, grupo y otros.

**Pregunta:** ¿Qué diferencia existe entre `chmod o-r documento.txt` y `chmod o= documento.txt`?

---

## 5. Permisos numéricos

Linux también permite representar los permisos mediante números.

Cada permiso tiene un valor:

| Permiso | Valor |
|---|---:|
| Lectura (`r`) | 4 |
| Escritura (`w`) | 2 |
| Ejecución (`x`) | 1 |

Para obtener el valor de un conjunto de permisos, sumamos sus números.

Ejemplos:

| Permisos | Operación | Resultado |
|---|---|---:|
| `rwx` | 4 + 2 + 1 | 7 |
| `rw-` | 4 + 2 | 6 |
| `r-x` | 4 + 1 | 5 |
| `r--` | 4 | 4 |
| `-wx` | 2 + 1 | 3 |
| `--x` | 1 | 1 |
| `---` | 0 | 0 |

Los tres números representan:

```text
chmod 755 archivo
      │││
      ││└── Otros
      │└─── Grupo
      └──── Propietario
```

### Ejercicio 6. Aplicar permisos 755

```bash
chmod 755 documento.txt
```

Esto establece:

- Propietario: `7` = lectura, escritura y ejecución.
- Grupo: `5` = lectura y ejecución.
- Otros: `5` = lectura y ejecución.

Comprueba:

```bash
ls -l documento.txt
```

El resultado de permisos será:

```text
-rwxr-xr-x
```

### Ejercicio 7. Aplicar permisos 644

```bash
chmod 644 documento.txt
```

Esto establece:

- Propietario: lectura y escritura.
- Grupo: solamente lectura.
- Otros: solamente lectura.

El resultado será:

```text
-rw-r--r--
```

### Ejercicio 8. Aplicar permisos 600

```bash
chmod 600 documento.txt
```

El propietario podrá leer y escribir. El grupo y los demás usuarios no tendrán permisos.

Resultado:

```text
-rw-------
```

**Reflexión:** ¿Qué configuración sería más adecuada para un archivo privado que solamente debe consultar su propietario?

### Resumen de permisos habituales

| Permiso | Propietario | Grupo | Otros |
|---|---|---|---|
| `777` | Todo | Todo | Todo |
| `755` | Todo | Leer y ejecutar | Leer y ejecutar |
| `750` | Todo | Leer y ejecutar | Nada |
| `700` | Todo | Nada | Nada |
| `644` | Leer y escribir | Leer | Leer |
| `640` | Leer y escribir | Leer | Nada |
| `600` | Leer y escribir | Nada | Nada |

**Advertencia:** No se deben utilizar permisos `777` indiscriminadamente. Permiten que cualquier usuario pueda modificar un archivo y, en un directorio, pueden facilitar la eliminación o sustitución de elementos.

---

## 6. Comprender la diferencia entre permisos de archivos y directorios

En un archivo:

- `r` permite leer su contenido.
- `w` permite modificarlo.
- `x` permite ejecutarlo.

En un directorio:

- `r` permite listar sus entradas.
- `w` permite crear, eliminar o renombrar entradas, normalmente junto con `x`.
- `x` permite atravesarlo y acceder a los elementos para los que también se tengan permisos suficientes.

### Ejercicio 9. Crear un directorio con permisos restringidos

Ejecuta:

```bash
mkdir privado
chmod 700 privado
ls -ld privado
```

**Explicación:**

- `mkdir privado`: crea el directorio.
- `chmod 700 privado`: concede todos los permisos al propietario y ninguno al grupo ni a otros.
- `ls -ld privado`: muestra los permisos del directorio, sin listar su contenido.

El resultado esperado comienza así:

```text
drwx------
```

Observa la `d` inicial: indica que se trata de un directorio.

---

## 7. Gestión de usuarios

Linux permite crear diferentes usuarios para que cada persona pueda trabajar con su propia cuenta.

### 7.1. Consultar el usuario actual

```bash
whoami
```

Muestra el nombre del usuario con el que estamos trabajando.

### 7.2. Consultar los identificadores del usuario

```bash
id
```

Muestra información como:

- UID: identificador numérico del usuario.
- GID: identificador numérico de su grupo principal.
- Grupos adicionales a los que pertenece.

Ejemplo orientativo:

```text
uid=1000(alumno) gid=1000(alumno) groups=1000(alumno),27(sudo)
```

### 7.3. Consultar los grupos

```bash
groups
```

Muestra los grupos a los que pertenece el usuario actual.

Para consultar los grupos de otro usuario:

```bash
groups nombre_usuario
```

### 7.4. Consultar los usuarios del sistema

```bash
cat /etc/passwd
```

Este archivo contiene información de las cuentas de usuario.

Cada línea tiene varios campos separados por dos puntos (`:`).

Ejemplo:

```text
alumno:x:1000:1000:Alumno:/home/alumno:/bin/bash
```

| Campo | Significado |
|---|---|
| `alumno` | Nombre de usuario |
| `x` | La contraseña no se almacena aquí; se guarda protegida en otro archivo |
| `1000` | UID |
| `1000` | GID principal |
| `Alumno` | Información descriptiva |
| `/home/alumno` | Directorio personal |
| `/bin/bash` | Shell de inicio |

**Importante:** No todos los registros de `/etc/passwd` corresponden a personas. También existen cuentas utilizadas por servicios y componentes del sistema.

---

## 8. Crear usuarios

En Ubuntu podemos utilizar el comando `adduser`.

**Nota sobre WSL:** Para las prácticas de administración, necesitaremos utilizar `sudo` cuando la operación requiera privilegios de administrador. Si tu usuario no tiene permisos de `sudo`, solicita al profesor que revise la configuración de Ubuntu.

### Ejercicio 10. Crear un usuario nuevo

```bash
sudo adduser alumno2
```

**Explicación línea por línea:**

- `sudo`: ejecuta el comando con privilegios administrativos.
- `adduser`: crea una nueva cuenta de usuario.
- `alumno2`: nombre de la cuenta que queremos crear.

Ubuntu solicitará una contraseña para el nuevo usuario y algunos datos adicionales.

Durante la práctica puedes dejar vacíos los campos opcionales pulsando Enter.

**Importante:** La contraseña no se muestra en pantalla mientras se escribe. Es el comportamiento normal de Linux.

### Ejercicio 11. Comprobar que el usuario existe

```bash
id alumno2
```

También puedes consultar:

```bash
grep '^alumno2:' /etc/passwd
```

**Explicación:**

- `grep` busca texto dentro de un archivo.
- `^alumno2:` indica que queremos encontrar una línea que comience exactamente por ese nombre seguido de dos puntos.

### Ejercicio 12. Cambiar la contraseña de un usuario

```bash
sudo passwd alumno2
```

**Explicación:**

- `passwd`: permite establecer o cambiar contraseñas.
- `alumno2`: indica la cuenta cuya contraseña queremos modificar.

El sistema solicitará la nueva contraseña y su confirmación.

---

## 9. Cambiar de usuario

Podemos cambiar temporalmente de usuario desde la terminal.

### Ejercicio 13. Cambiar a la cuenta creada

```bash
su - alumno2
```

**Explicación:**

- `su`: permite cambiar de usuario.
- `-`: inicia una sesión de inicio de sesión, cargando el entorno del usuario.
- `alumno2`: cuenta a la que queremos cambiar.

El sistema solicitará la contraseña de `alumno2`.

Comprueba:

```bash
whoami
```

Ahora debería aparecer:

```text
alumno2
```

Para regresar a la sesión anterior:

```bash
exit
```

**Importante:** Si Ubuntu WSL tiene restricciones en la configuración de la cuenta, el comportamiento de `su` puede variar. Si aparece un error, revisa que el usuario tenga contraseña asignada.

---

## 10. Gestión de grupos

Los grupos permiten asignar permisos a varios usuarios de forma conjunta.

Imaginemos una empresa con diez trabajadores que necesitan acceder a una carpeta compartida. En lugar de configurar los permisos usuario por usuario, podemos crear un grupo y añadirlos a él.

### Ejercicio 14. Crear un grupo

```bash
sudo groupadd departamento
```

**Explicación:**

- `sudo`: ejecuta la operación con privilegios administrativos.
- `groupadd`: crea un grupo.
- `departamento`: nombre del grupo.

Comprueba que existe:

```bash
getent group departamento
```

### Ejercicio 15. Añadir un usuario a un grupo

```bash
sudo usermod -aG departamento alumno2
```

**Explicación:**

- `usermod`: modifica una cuenta de usuario.
- `-a`: añade el nuevo grupo sin sustituir los grupos suplementarios existentes.
- `-G`: especifica los grupos suplementarios.
- `departamento`: grupo al que queremos añadir al usuario.
- `alumno2`: usuario que queremos modificar.

**MUY IMPORTANTE:** No olvides la opción `-a`. Utilizar `-G` sin `-a` puede reemplazar la lista de grupos suplementarios del usuario.

Comprueba:

```bash
groups alumno2
```

Debería aparecer el grupo `departamento`.

Si el usuario ya tenía una sesión abierta, puede necesitar cerrarla y volver a entrar para que se actualicen sus grupos efectivos.

### Ejercicio 16. Consultar información del grupo

```bash
getent group departamento
```

La salida tendrá una estructura parecida a:

```text
departamento:x:1002:alumno2
```

---

## 11. Cambiar el propietario de un archivo

El comando `chown` significa *Change Owner*.

Permite cambiar el propietario y, si se indica, el grupo de un archivo o directorio.

### Ejercicio 17. Crear un archivo para otro usuario

Regresa a tu usuario habitual y entra en la carpeta de prácticas:

```bash
exit
cd ~/PracticaPermisos
```

Crea un archivo:

```bash
touch informe.txt
```

Comprueba su propietario:

```bash
ls -l informe.txt
```

Ahora cambia el propietario:

```bash
sudo chown alumno2 informe.txt
```

**Explicación:**

- `sudo`: ejecuta la operación con privilegios administrativos.
- `chown`: cambia el propietario.
- `alumno2`: nuevo propietario.
- `informe.txt`: archivo afectado.

Comprueba:

```bash
ls -l informe.txt
```

El propietario debería aparecer como `alumno2`.

### Ejercicio 18. Cambiar propietario y grupo

```bash
sudo chown alumno2:departamento informe.txt
```

**Explicación:**

- `alumno2`: nuevo propietario.
- `:`: separa propietario y grupo.
- `departamento`: nuevo grupo propietario.
- `informe.txt`: archivo que modificamos.

Comprueba:

```bash
ls -l informe.txt
```

### Ejercicio 19. Cambiar solamente el grupo

```bash
sudo chgrp departamento informe.txt
```

**Explicación:**

`chgrp` permite cambiar el grupo propietario de un archivo o directorio.

---

## 12. Práctica guiada: carpeta compartida de una empresa

Vamos a simular una pequeña empresa.

Tenemos dos trabajadores:

- `alumno`: usuario principal de la práctica.
- `alumno2`: segundo trabajador.

Ambos deben pertenecer al grupo `departamento`.

Queremos crear una carpeta compartida donde los miembros del grupo puedan trabajar.

### Paso 1. Crear la carpeta compartida

```bash
sudo mkdir /opt/empresa
```

**Explicación:**

- `sudo`: necesitamos privilegios administrativos para crear la carpeta en `/opt`.
- `mkdir`: crea el directorio.
- `/opt/empresa`: ruta donde se creará.

### Paso 2. Asignar el grupo propietario

```bash
sudo chown root:departamento /opt/empresa
```

El propietario será `root` y el grupo propietario será `departamento`.

### Paso 3. Configurar los permisos

```bash
sudo chmod 770 /opt/empresa
```

Esto establece:

- Propietario (`root`): lectura, escritura y ejecución.
- Grupo (`departamento`): lectura, escritura y ejecución.
- Otros: ningún permiso.

Comprueba:

```bash
ls -ld /opt/empresa
```

El resultado esperado será parecido a:

```text
drwxrwx--- root departamento /opt/empresa
```

### Paso 4. Crear un archivo de prueba

```bash
sudo touch /opt/empresa/documento.txt
```

Asigna el grupo:

```bash
sudo chown root:departamento /opt/empresa/documento.txt
```

Configura los permisos:

```bash
sudo chmod 660 /opt/empresa/documento.txt
```

El propietario y el grupo podrán leer y escribir. Los demás no tendrán permisos.

### Paso 5. Comprobar los resultados

```bash
ls -l /opt/empresa
```

Observa el propietario, el grupo y los permisos del archivo.

**Reflexión:** ¿Qué sucedería si otro usuario que no pertenece al grupo `departamento` intentase acceder a la carpeta?

---

## 13. Concepto adicional: sudo y privilegios administrativos

`sudo` permite ejecutar determinados comandos con privilegios administrativos, siempre que la cuenta tenga autorización.

Ejemplo:

```bash
sudo apt update
```

Este comando actualiza la información de los repositorios de paquetes.

No significa que debamos ejecutar siempre todos los comandos con `sudo`.

**Buenas prácticas:**

- Trabajar con una cuenta normal.
- Utilizar `sudo` únicamente cuando sea necesario.
- No compartir contraseñas.
- No conceder privilegios administrativos a usuarios que no los necesiten.
- Comprobar siempre qué comando se va a ejecutar.

---

## 14. Actividad individual de evaluación

### Escenario

Una empresa incorpora dos trabajadores nuevos y necesita organizar sus permisos de acceso.

Debes realizar las siguientes operaciones:

1. Crear un usuario llamado `trabajador1`.
2. Crear un usuario llamado `trabajador2`.
3. Asignar una contraseña a cada usuario.
4. Crear un grupo llamado `oficina`.
5. Añadir ambos usuarios al grupo `oficina`.
6. Comprobar que los dos pertenecen al grupo.
7. Crear el directorio `/opt/oficina`.
8. Asignar `root` como propietario y `oficina` como grupo propietario.
9. Configurar los permisos `770` para el directorio.
10. Crear un archivo llamado `informe.txt` dentro del directorio.
11. Asignar el grupo `oficina` al archivo.
12. Configurar los permisos `660` para el archivo.
13. Mostrar los permisos, propietario y grupo del directorio y del archivo.
14. Explicar qué podría hacer un usuario que pertenezca al grupo `oficina`.
15. Explicar qué podría hacer un usuario que no pertenezca al grupo.

### Evidencias que debe entregar el alumno

- Captura de la creación de los usuarios.
- Captura de la consulta de grupos.
- Captura de los permisos del directorio.
- Captura de los permisos del archivo.
- Breve explicación de la configuración realizada.

**No se deben compartir contraseñas reales ni utilizar contraseñas personales.** Para la práctica se utilizarán credenciales ficticias.

---

## 15. Preguntas de comprobación

1. ¿Qué diferencia existe entre propietario, grupo y otros?
2. ¿Qué significa el permiso `r`?
3. ¿Qué significa el permiso `w`?
4. ¿Qué significa el permiso `x`?
5. ¿Qué diferencia existe entre los permisos de un archivo y los de un directorio?
6. ¿Qué comando permite consultar los permisos de un archivo?
7. ¿Qué significa `chmod 755`?
8. ¿Qué significa `chmod 640`?
9. ¿Para qué sirve el comando `chown`?
10. ¿Para qué sirve `groupadd`?
11. ¿Qué información muestra el comando `id`?
12. ¿Qué diferencia existe entre `su` y `sudo`?
13. ¿Por qué es importante utilizar `-aG` al añadir un usuario a un grupo?
14. ¿Por qué no es recomendable utilizar permisos `777`?
15. ¿Qué ventajas tiene organizar los permisos mediante grupos?

---

## 16. Resumen de comandos

| Comando | Función |
|---|---|
| `ls -l` | Consultar permisos y propietarios |
| `ls -ld` | Consultar información de un directorio |
| `chmod` | Modificar permisos |
| `chown` | Cambiar propietario y grupo |
| `chgrp` | Cambiar grupo propietario |
| `whoami` | Consultar usuario actual |
| `id` | Consultar UID, GID y grupos |
| `groups` | Consultar grupos de un usuario |
| `adduser` | Crear usuarios |
| `passwd` | Establecer o cambiar contraseñas |
| `usermod` | Modificar usuarios |
| `groupadd` | Crear grupos |
| `getent group` | Consultar información de un grupo |
| `su` | Cambiar de usuario |
| `sudo` | Ejecutar comandos con privilegios autorizados |
| `cat /etc/passwd` | Consultar registros de cuentas |
| `grep` | Buscar texto en archivos |

---

## 17. Recomendaciones de seguridad

- No trabajar habitualmente como `root`.
- No utilizar permisos `777` como solución general.
- No conceder privilegios administrativos sin justificación.
- Utilizar grupos para gestionar permisos compartidos.
- Evitar contraseñas débiles o reutilizadas.
- Revisar periódicamente las cuentas y los grupos.
- Aplicar el principio de mínimo privilegio: cada usuario debe disponer únicamente de los permisos necesarios para realizar su trabajo.

**Idea fundamental de la sesión:** En Linux no basta con saber dónde está un archivo. También debemos saber quién puede acceder a él y qué puede hacer con él.
