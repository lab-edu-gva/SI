---
title: "Práctica 01 – Primeros pasos con Linux y Ubuntu"
module: "MF0486_3 – Seguridad en equipos informáticos"
unit: "UD1 – Fundamentos de seguridad informática, amenazas y gestión de riesgos"
session: "S01"
duration: "90 minutos"
level: "Iniciación"
environment: "Ubuntu mediante WSL en Windows"
---

# Práctica 01 – Primeros pasos con Linux y Ubuntu

**Módulo:** MF0486_3 – Seguridad en equipos informáticos  
**Unidad:** UD1 – Fundamentos de seguridad informática, amenazas y gestión de riesgos  
**Sesión:** S01 – Primeros pasos con Linux  
**Duración estimada:** 90 minutos  
**Nivel:** Iniciación  
**Entorno:** Ubuntu mediante WSL en Windows

---

## 1. Objetivos

- Conocer la terminal de Linux.
- Comprender cómo se organiza el sistema de archivos.
- Aprender a desplazarse entre directorios.
- Crear, modificar, copiar y eliminar archivos.
- Consultar información del sistema.
- Familiarizarse con los comandos básicos de Linux.

## 2. Abrir la terminal de Ubuntu

Abre Ubuntu desde el menú de inicio de Windows.

Aparecerá una pantalla con una línea parecida a esta:

```bash
usuario@equipo:~$
```

Esta línea se denomina **prompt** e indica que Linux está esperando una instrucción.

- `usuario`: nombre del usuario.
- `equipo`: nombre del ordenador.
- `~`: directorio personal del usuario.
- `$`: indica que trabajamos como usuario normal.

**Importante:** Los comandos se escriben después del símbolo `$`. No hay que escribir el propio símbolo.

## 3. Conocer dónde estamos

### Ejercicio 1. Identificar nuestro directorio

Ejecuta:

```bash
pwd
```

**Explicación:**

`pwd` significa *Print Working Directory*.

Muestra la ruta completa del directorio en el que nos encontramos.

Ejemplo:

```text
/home/alumno
```

### Ejercicio 2. Ver el contenido de una carpeta

Ejecuta:

```bash
ls
```

**Explicación:**

`ls` significa *List*.

Muestra los archivos y directorios de la ubicación actual.

Prueba también:

```bash
ls -l
```

La opción `-l` muestra información detallada.

Ahora ejecuta:

```bash
ls -la
```

La opción `-a` permite mostrar también los archivos ocultos.

**Pregunta:** ¿Qué diferencias encuentras entre los tres comandos?

## 4. Movernos por Linux

### Ejercicio 3. Crear nuestro primer directorio

```bash
mkdir PracticaLinux
```

**Explicación:**

`mkdir` significa *Make Directory*.

Sirve para crear directorios.

Comprueba que existe:

```bash
ls
```

### Ejercicio 4. Entrar en una carpeta

```bash
cd PracticaLinux
```

**Explicación:**

`cd` significa *Change Directory*.

Permite cambiar de directorio.

Comprueba dónde estás:

```bash
pwd
```

### Ejercicio 5. Volver al directorio anterior

```bash
cd ..
```

**Explicación:**

Los dos puntos `..` representan el directorio padre.

Vuelve a entrar en la carpeta:

```bash
cd PracticaLinux
```

## 5. Crear y gestionar archivos

### Ejercicio 6. Crear nuestro primer archivo

```bash
touch presentacion.txt
```

**Explicación:**

`touch` permite crear archivos vacíos si no existen.

Comprueba:

```bash
ls -l
```

### Ejercicio 7. Escribir contenido en un archivo

```bash
echo "Hola, estoy aprendiendo Linux" > presentacion.txt
```

**Explicación:**

- `echo` muestra un texto o lo envía a otro destino.
- `>` redirige el contenido hacia un archivo.
- Si el archivo ya contiene información, esta se sobrescribe.

Comprueba su contenido:

```bash
cat presentacion.txt
```

**Explicación:**

`cat` permite mostrar el contenido de un archivo de texto.

### Ejercicio 8. Añadir más contenido

```bash
echo "Estoy realizando mi primera práctica de terminal" >> presentacion.txt
```

**Explicación:**

El operador `>>` añade contenido al final del archivo sin borrar lo anterior.

Comprueba:

```bash
cat presentacion.txt
```

Diferencia entre operadores:

| Operador | Funcionamiento |
|---|---|
| `>` | Sobrescribe el contenido |
| `>>` | Añade contenido al final |

## 6. Copiar, mover y renombrar archivos

### Ejercicio 9. Copiar un archivo

```bash
cp presentacion.txt copia.txt
```

**Explicación:**

`cp` significa *Copy*.

Copia un archivo manteniendo el original.

Comprueba:

```bash
ls
```

### Ejercicio 10. Renombrar un archivo

```bash
mv copia.txt presentacion_copia.txt
```

**Explicación:**

`mv` significa *Move*.

Sirve para mover archivos o cambiarles el nombre.

Comprueba:

```bash
ls
```

### Ejercicio 11. Crear un directorio y mover archivos

Primero crea una carpeta:

```bash
mkdir Documentos
```

Ahora mueve el archivo:

```bash
mv presentacion_copia.txt Documentos/
```

Comprueba:

```bash
ls
ls Documentos
```

## 7. Eliminar archivos y directorios

> **ATENCIÓN:** Estos comandos eliminan elementos. Generalmente no solicitan confirmación.

### Ejercicio 12. Eliminar un archivo

```bash
rm Documentos/presentacion_copia.txt
```

**Explicación:**

`rm` significa *Remove*.

Elimina archivos.

### Ejercicio 13. Eliminar un directorio vacío

```bash
rmdir Documentos
```

**Explicación:**

`rmdir` elimina directorios vacíos.

Si el directorio contiene archivos, no permitirá eliminarlo.

## 8. Consultar información del sistema

Ejecuta los siguientes comandos y observa sus resultados.

| Comando | Función |
|---|---|
| `whoami` | Muestra el usuario actual. |
| `date` | Muestra fecha y hora. |
| `hostname` | Muestra el nombre del equipo. |
| `uname -a` | Muestra información del kernel. |
| `clear` | Limpia la pantalla. |
| `history` | Muestra el historial de comandos. |
| `df -h` | Muestra el espacio de los sistemas de archivos. |
| `free -h` | Muestra información de memoria. |

Por ejemplo:

```bash
whoami
```

Muestra el nombre del usuario actual.

```bash
uname -a
```

Muestra información del kernel de Linux.

## 9. Práctica final: crear una estructura de carpetas

Vamos a crear la siguiente estructura:

```text
MiLinux/
├── Documentos/
│   ├── apuntes.txt
│   └── tareas.txt
├── Imagenes/
└── Copias/
```

### Paso 1. Crear la carpeta principal

```bash
mkdir MiLinux
```

### Paso 2. Entrar en ella

```bash
cd MiLinux
```

### Paso 3. Crear las tres carpetas

```bash
mkdir Documentos Imagenes Copias
```

Podemos crear varios directorios en una única instrucción separando sus nombres mediante espacios.

### Paso 4. Crear los archivos

```bash
touch Documentos/apuntes.txt
touch Documentos/tareas.txt
```

### Paso 5. Introducir contenido

```bash
echo "Mis primeros apuntes de Linux" > Documentos/apuntes.txt
echo "Practicar comandos todos los días" > Documentos/tareas.txt
```

### Paso 6. Comprobar la estructura

```bash
ls -R
```

La opción `-R` significa *Recursive* y permite mostrar también el contenido de los subdirectorios.

### Paso 7. Crear una copia de seguridad

```bash
cp Documentos/apuntes.txt Copias/
```

### Paso 8. Comprobar la copia

```bash
ls Copias
cat Copias/apuntes.txt
```

## 10. Actividad individual de evaluación

Realiza las siguientes tareas sin copiar directamente los comandos anteriores.

1. Crear una carpeta llamada `ExamenLinux`.
2. Dentro, crear tres carpetas: `Personal`, `Trabajo` y `Copias`.
3. Dentro de `Personal`, crear un archivo llamado `datos.txt`.
4. Introducir tu nombre y apellidos en el archivo.
5. Añadir una segunda línea indicando que estás aprendiendo Linux.
6. Mostrar el contenido del archivo.
7. Copiar `datos.txt` dentro de `Copias`.
8. Renombrar la copia como `datos_seguridad.txt`.
9. Mostrar todo el árbol de directorios.
10. Consultar el usuario actual y el nombre del equipo.

## 11. Preguntas de comprobación

1. ¿Qué comando permite saber en qué directorio estamos?
2. ¿Qué comando crea un directorio?
3. ¿Qué diferencia existe entre `>` y `>>`?
4. ¿Qué comando permite copiar un archivo?
5. ¿Qué hace `cd ..`?
6. ¿Qué comando permite consultar el contenido de un archivo?
7. ¿Qué diferencia existe entre `rm` y `rmdir`?
8. ¿Qué información proporciona `uname -a`?
9. ¿Para qué sirve el comando `history`?
10. ¿Qué sucede cuando ejecutamos `mv archivo.txt nuevo.txt`?

## 12. Comandos aprendidos

| Comando | Función |
|---|---|
| `pwd` | Mostrar directorio actual |
| `ls` | Listar contenido |
| `mkdir` | Crear directorios |
| `cd` | Cambiar de directorio |
| `touch` | Crear archivos vacíos |
| `echo` | Mostrar o escribir texto |
| `cat` | Mostrar contenido de archivos |
| `cp` | Copiar archivos |
| `mv` | Mover o renombrar |
| `rm` | Eliminar archivos |
| `rmdir` | Eliminar directorios vacíos |
| `whoami` | Consultar usuario |
| `date` | Consultar fecha y hora |
| `hostname` | Consultar nombre del equipo |
| `uname` | Consultar información del kernel |
| `clear` | Limpiar pantalla |
| `history` | Consultar historial |
| `df` | Consultar espacio de almacenamiento |
| `free` | Consultar memoria |

---

## Recomendaciones de seguridad

Durante esta primera sesión:

- No utilizar `sudo`.
- No ejecutar comandos que no se comprendan.
- No utilizar `rm -rf`.
- Trabajar únicamente dentro de las carpetas de prácticas.
- Leer siempre los comandos antes de ejecutarlos.

**Consejo:** En Linux, comprender un comando antes de ejecutarlo es mucho más importante que memorizarlo.
