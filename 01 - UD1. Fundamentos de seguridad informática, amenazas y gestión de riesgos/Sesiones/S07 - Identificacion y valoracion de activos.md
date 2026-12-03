# S07 – Identificación y valoración de activos

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Unidad:** Fundamentos de seguridad informática y gestión de riesgos  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Reconocer qué se considera un activo en seguridad informática.
- Diferenciar activos de información, software, hardware, servicios e instalaciones.
- Identificar propietarios y responsables de los activos.
- Valorar la importancia de los activos para la organización.
- Comprender las dependencias entre activos.

## 2. ¿Qué es un activo?

Un activo es cualquier elemento que tiene valor para una organización y que debe protegerse.

En seguridad informática no son activos únicamente los ordenadores o servidores. También lo son los datos, las aplicaciones, los servicios, las personas, los procedimientos y las instalaciones que permiten trabajar.

Ejemplos:

- Base de datos de clientes.
- Aplicación de facturación.
- Servidor de archivos.
- Ordenadores de los empleados.
- Conexión a Internet.
- Sistema de alimentación eléctrica.
- Personal técnico con conocimientos especializados.
- Copias de seguridad.

## 3. Tipos de activos

### 3.1. Información y datos

Suelen ser los activos más importantes porque contienen el conocimiento y la actividad de la organización.

Ejemplos: expedientes, nóminas, datos de clientes, contratos, credenciales y documentación interna.

### 3.2. Software y aplicaciones

Programas y sistemas que permiten procesar información.

Ejemplos: sistema operativo, ERP, CRM, aplicación de facturación, servidor web y gestor de bases de datos.

### 3.3. Hardware

Elementos físicos utilizados para procesar, almacenar o transmitir información.

Ejemplos: servidores, portátiles, discos, routers, switches y dispositivos móviles.

### 3.4. Servicios

Funciones que la organización necesita para trabajar.

Ejemplos: correo electrónico, acceso a Internet, alojamiento web, autenticación y servicio de copias de seguridad.

### 3.5. Instalaciones y soportes

Incluyen edificios, salas técnicas, cableado, sistemas eléctricos, soportes extraíbles y armarios de comunicaciones.

### 3.6. Personas y organización

El conocimiento de los trabajadores, los administradores y los procedimientos también puede ser un activo.

## 4. Inventario de activos

El primer paso práctico consiste en elaborar un inventario.

Un inventario permite saber:

- Qué activos existen.
- Dónde se encuentran.
- Quién es responsable de ellos.
- Para qué se utilizan.
- Qué información manejan.
- De qué otros activos dependen.
- Qué importancia tienen para la actividad.

Ejemplo de ficha:

| Campo | Ejemplo |
|---|---|
| Identificador | ACT-001 |
| Nombre | Servidor de aplicaciones |
| Tipo | Hardware / servicio |
| Ubicación | Sala técnica |
| Responsable | Departamento de sistemas |
| Información tratada | Pedidos y clientes |
| Dependencias | Red, electricidad, almacenamiento |
| Criticidad | Alta |

El propietario del activo es quien responde de su valor y uso desde el punto de vista de la organización. El custodio o responsable técnico puede encargarse de su operación y protección diaria.

## 5. Valoración de activos

No todos los activos tienen el mismo valor. Para valorar uno debemos estudiar las consecuencias que tendría su pérdida, alteración, divulgación o indisponibilidad.

Podemos utilizar una escala sencilla:

- **1 – Muy bajo:** la actividad apenas se ve afectada.
- **2 – Bajo:** existe una molestia limitada.
- **3 – Medio:** se interrumpe parcialmente una actividad.
- **4 – Alto:** se producen pérdidas importantes o interrupciones relevantes.
- **5 – Crítico:** se compromete la continuidad del negocio o se producen consecuencias muy graves.

La escala debe definirse antes de valorar para que todos utilicen los mismos criterios.

### 5.1. Valoración según dimensiones

Un activo puede tener valores distintos según la dimensión de seguridad.

| Activo | Confidencialidad | Integridad | Disponibilidad |
|---|---:|---:|---:|
| Nóminas | 5 | 5 | 3 |
| Catálogo público | 1 | 4 | 4 |
| Servidor de ventas | 3 | 5 | 5 |
| Copia de archivo histórico | 4 | 4 | 2 |

Los números son un ejemplo didáctico, no una valoración universal.

## 6. Dependencias entre activos

Los activos suelen depender unos de otros.

Ejemplo de una tienda online:

- Los clientes utilizan la aplicación web.
- La aplicación web consulta una base de datos.
- La base de datos se ejecuta en un servidor.
- El servidor necesita electricidad y conectividad.
- El personal técnico necesita acceso administrativo para mantenerlo.

Si falla la electricidad, pueden quedar fuera de servicio varios activos que dependen de ella.

Por eso, proteger únicamente el activo visible no siempre es suficiente. También hay que identificar sus dependencias.

## 7. Criterios para priorizar activos

Para determinar qué activos requieren mayor atención podemos valorar:

- Importancia para la actividad.
- Sensibilidad de la información.
- Número de usuarios afectados.
- Dependencias con otros sistemas.
- Consecuencias económicas de una interrupción.
- Consecuencias legales o contractuales.
- Tiempo necesario para recuperar el servicio.

La valoración debe justificarse. No basta con asignar un número sin explicar por qué.

## 8. Ejemplo guiado: clínica dental

Una clínica dispone de:

1. Aplicación de gestión de pacientes.
2. Base de datos con historiales.
3. Ordenadores de recepción.
4. Red local.
5. Servicio de Internet.
6. Sistema de copias de seguridad.
7. Sistema eléctrico.

La base de datos de historiales puede tener una valoración muy alta en confidencialidad e integridad. La aplicación de gestión puede tener una disponibilidad alta porque su caída impide consultar citas y organizar la atención.

La red y la electricidad quizá no contengan información por sí mismas, pero son dependencias necesarias para prestar el servicio.

## 9. Actividades

### Actividad 1. Clasificación

Clasifica los siguientes elementos como información, software, hardware, servicio, instalación/soporte o personas/procedimientos:

- Base de datos de proveedores.
- Router.
- Aplicación de nóminas.
- Servicio de correo electrónico.
- Sala de servidores.
- Administrador de sistemas.
- Procedimiento de recuperación.
- Disco externo de copias.

### Actividad 2. Inventario

Una pequeña asesoría tiene cinco ordenadores, un servidor, una aplicación de contabilidad, una base de datos de clientes, correo electrónico y un sistema de copias.

Elabora un inventario con al menos seis activos. Para cada uno indica:

- Identificador.
- Nombre.
- Tipo.
- Responsable.
- Información o servicio relacionado.
- Criticidad de 1 a 5.
- Justificación de la valoración.

### Actividad 3. Dependencias

Dibuja un esquema de dependencias para una tienda online. Incluye como mínimo aplicación web, base de datos, servidor, red, electricidad y personal técnico.

Explica qué servicios podrían verse afectados si falla el servidor o la conexión a Internet.
