---
modulo: MF0486_3
jornada: 5
titulo: Diseño y validación de reglas de cortafuegos
tipo: practica-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# Práctica 5. Diseño y validación de reglas de cortafuegos

## Objetivos

- Diseñar reglas de filtrado.
- Aplicar denegación por defecto.
- Diferenciar tráfico entrante, saliente y entre redes.
- Justificar cada excepción.

## Parte A. Práctica guiada: política para una pequeña red

### Escenario

Una empresa tiene:
- Red de usuarios: `192.168.20.0/24`.
- Red de servidores: `192.168.30.0/24`.
- Red de invitados: `192.168.40.0/24`.
- Servidor web: `192.168.30.10`.
- Servidor de base de datos: `192.168.30.20`.
- Equipo de administración: `192.168.20.10`.

Servicios necesarios:
- Internet para usuarios e invitados.
- HTTPS público hacia el servidor web.
- La aplicación web necesita consultar la base de datos.
- El equipo de administración necesita SSH al servidor web.
- Invitados no deben acceder a redes internas.

### Paso 1. Identificar comunicaciones legítimas

Dibuja las tres redes y los servidores. Traza una flecha por cada comunicación necesaria e indica quién inicia la conexión.

### Paso 2. Construir reglas

Completa:

| Nº | Origen | Destino | Protocolo/puerto | Acción | Motivo |
|---:|---|---|---|---|---|

Incluye reglas para:
1. HTTPS desde Internet al servidor web.
2. Aplicación web a base de datos.
3. Administración a servidor web por SSH.
4. Invitados hacia redes internas.
5. Salida a Internet de usuarios e invitados.

### Paso 3. Aplicar denegación por defecto

Añade una política final que bloquee comunicaciones no autorizadas. Explica por qué las excepciones deben ser específicas.

### Paso 4. Revisar el orden de reglas

Analiza este ejemplo conceptual:
- Regla 1: permitir todo el tráfico desde cualquier origen a la red de servidores.
- Regla 2: denegar invitados a la red de servidores.

Explica por qué el orden puede hacer que la segunda regla no cumpla su objetivo en equipos que procesan las reglas de forma secuencial.

### Paso 5. Preparar pruebas

Define pruebas para comprobar:
- HTTPS funciona desde el exterior.
- SSH solo funciona desde el equipo autorizado.
- La aplicación llega a la base de datos.
- Invitados no alcanzan servidores.
- Los usuarios mantienen acceso a Internet.

No es necesario modificar el router real: se evaluará el diseño y las pruebas propuestas.

## Parte B. Ejercicio completo: red de una academia

### Enunciado

Una academia dispone de cuatro segmentos:
- Administración: `10.10.10.0/24`.
- Docentes: `10.10.20.0/24`.
- Alumnado: `10.10.30.0/24`.
- Servidores: `10.10.40.0/24`.

Servidores:
- Web: `10.10.40.10`, TCP 443.
- Aplicación de gestión: `10.10.40.20`, TCP 8443.
- Base de datos: `10.10.40.30`, TCP 5432.
- Servicio DNS interno: `10.10.40.53`, TCP/UDP 53.

Necesidades:
- Todos los segmentos necesitan resolver nombres mediante DNS interno.
- Alumnado y docentes necesitan HTTPS hacia la web.
- Docentes y administración necesitan acceder a la aplicación de gestión.
- Solo la aplicación de gestión puede acceder a la base de datos.
- Administración puede administrar servidores desde una estación específica.
- Alumnado no debe iniciar conexiones hacia administración ni hacia la red de servidores, salvo los servicios expresamente autorizados.
- Todos necesitan Internet.

### Trabajo que debe entregarse

1. Diagrama de red.
2. Tabla completa de reglas, con al menos 12 entradas.
3. Política por defecto para cada zona.
4. Justificación de cada permiso.
5. Identificación de reglas redundantes o demasiado amplias.
6. Plan de pruebas con al menos 10 comprobaciones.
7. Procedimiento de cambio y reversión.

### Condiciones

- No se permite una regla «permitir todo» entre segmentos.
- Debe distinguirse tráfico hacia el servicio DNS y tráfico hacia otros servicios.
- Debe identificarse quién inicia cada comunicación.
- No se aplicarán reglas en infraestructura real sin autorización.

### Entrega

PDF `Practica05_Firewall_Apellidos.pdf`.

## Lista de comprobación

- [ ] Diagrama de red.
- [ ] Doce reglas o más.
- [ ] Denegación por defecto.
- [ ] Justificación de permisos.
- [ ] Revisión de reglas amplias.
- [ ] Diez pruebas.
- [ ] Plan de reversión.
