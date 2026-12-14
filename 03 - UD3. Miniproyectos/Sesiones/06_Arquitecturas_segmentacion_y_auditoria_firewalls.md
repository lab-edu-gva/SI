---
modulo: MF0486_3
titulo: Arquitecturas, segmentación y auditoría de cortafuegos
tipo: material-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# 6. Arquitecturas, segmentación y auditoría de cortafuegos

## 6.1. Por qué separar redes

Una red plana permite que muchos equipos se comuniquen directamente. Si un equipo se compromete, el atacante puede intentar alcanzar otros sistemas con menos barreras. La segmentación divide la infraestructura en zonas con necesidades y niveles de confianza distintos.

Ejemplos de segmentos:
- Usuarios corporativos.
- Servidores.
- Administración de sistemas.
- Invitados.
- Dispositivos IoT.
- Copias de seguridad.
- Sistemas de producción.

La separación debe acompañarse de reglas de comunicación. Crear VLAN distintas sin controlar el tráfico entre ellas no garantiza aislamiento.

## 6.2. VLAN y subredes

Una VLAN permite separar lógicamente dominios de difusión en switches compatibles. Cada VLAN suele asociarse a una subred IP y a una interfaz de encaminamiento o puerta de enlace.

El tráfico entre VLAN requiere normalmente un dispositivo de capa 3, como un router o switch multicapa, donde pueden aplicarse ACL o políticas de firewall.

Ejemplo de diseño:

| VLAN | Uso | Subred de ejemplo |
|---:|---|---|
| 10 | Administración | 192.168.10.0/24 |
| 20 | Usuarios | 192.168.20.0/24 |
| 30 | Servidores | 192.168.30.0/24 |
| 40 | Invitados | 192.168.40.0/24 |
| 50 | Gestión | 192.168.50.0/24 |

Las direcciones son ilustrativas. La planificación real debe evitar solapamientos con redes existentes y contemplar VPN, sedes y crecimiento.

## 6.3. Zonas de seguridad

Una arquitectura puede dividirse en zonas según la función y el nivel de confianza:

- Zona externa: redes no confiables, como Internet.
- DMZ: servicios que deben ser accesibles desde el exterior.
- Red interna: sistemas de trabajo.
- Zona de servidores: aplicaciones y bases de datos.
- Zona de gestión: administración de infraestructura.
- Zona de copias: almacenamiento de respaldo con acceso restringido.

La DMZ permite publicar servicios sin situarlos directamente en la red interna. No debe considerarse una zona completamente segura: un servidor de la DMZ puede ser comprometido y necesita estar limitado.

## 6.4. Arquitecturas perimetrales

En una arquitectura sencilla, un firewall separa Internet de la red interna. En una arquitectura con DMZ, el firewall aplica políticas distintas entre Internet, DMZ e interior.

Puede utilizarse un único dispositivo con varias interfaces o zonas, o varios dispositivos en diseños más complejos. La elección depende del riesgo, disponibilidad, presupuesto y capacidad de administración.

El objetivo es que un compromiso en un servicio público no proporcione automáticamente acceso a los sistemas internos.

## 6.5. Principio de confianza cero

El enfoque Zero Trust evita conceder confianza implícita por el simple hecho de que un equipo esté dentro de la red corporativa. Cada acceso debe evaluarse considerando identidad, dispositivo, recurso, contexto y política.

No significa instalar un único producto ni eliminar toda la red interna. Es una estrategia que combina autenticación fuerte, mínimo privilegio, segmentación, evaluación continua y registros.

## 6.6. ACL y políticas de comunicación

Una ACL (lista de control de acceso) contiene reglas que permiten o deniegan tráfico. Puede aplicarse en routers, switches o firewalls.

Las ACL deben documentarse y probarse. En algunos equipos el orden de las entradas importa y puede existir una denegación implícita al final. Hay que conocer el comportamiento concreto del fabricante.

## 6.7. Alta disponibilidad y continuidad

Un firewall puede convertirse en un punto único de fallo. En entornos críticos se puede implantar alta disponibilidad con dos dispositivos coordinados. Si uno falla, el otro asume el servicio según el diseño.

La alta disponibilidad no sustituye a las copias de configuración ni a los procedimientos de recuperación. También hay que probar actualizaciones, sincronización y comportamiento ante fallos.

## 6.8. Auditoría de reglas

Auditar un firewall significa comprobar si la configuración es coherente con la política de seguridad y las necesidades reales.

Revisión recomendada:
1. Obtener copia autorizada de la configuración.
2. Identificar interfaces, zonas y rutas.
3. Exportar las reglas y su orden.
4. Identificar reglas duplicadas o contradictorias.
5. Buscar permisos demasiado amplios.
6. Detectar servicios publicados sin justificación.
7. Comprobar reglas temporales caducadas.
8. Revisar registros y cambios.
9. Contrastar reglas con responsables de los servicios.
10. Documentar hallazgos y acciones.

No se deben realizar pruebas intrusivas sobre sistemas ajenos o de producción sin autorización expresa.

## 6.9. Indicadores de una configuración débil

- Reglas que permiten cualquier origen y destino.
- Administración accesible desde Internet.
- Servicios internos publicados sin necesidad.
- Red de invitados con acceso a redes corporativas.
- Ausencia de registros.
- Reglas sin descripción ni responsable.
- Excepciones permanentes que nacieron como temporales.
- Firmware sin soporte o sin actualizar.
- Falta de copia de configuración.
- No existe procedimiento de cambio.

## 6.10. Gestión de cambios

Una modificación del firewall puede dejar una organización sin correo, web o acceso remoto. Por eso debe existir un proceso:

1. Solicitud con motivo.
2. Evaluación del impacto.
3. Aprobación.
4. Copia de configuración actual.
5. Plan de aplicación y reversión.
6. Ventana de mantenimiento.
7. Pruebas.
8. Registro del resultado.

Los cambios urgentes también deben documentarse y revisarse después.

## 6.11. Documentación de red

Un documento técnico debería incluir diagrama de red, direccionamiento, VLAN, zonas, interfaces, reglas relevantes, responsables, dependencias y procedimiento de recuperación.

El diagrama debe reflejar la realidad. Un esquema antiguo puede llevar a aplicar reglas incorrectas o a creer que una red está aislada cuando no lo está.

## Caso guiado

Una empresa tiene una red plana con 25 equipos, un servidor de archivos, una aplicación web pública y Wi-Fi de invitados. El personal técnico administra todos los dispositivos desde su portátil habitual.

Diseña una segmentación por zonas. Define qué comunicaciones son necesarias entre ellas y cuáles deben bloquearse. Incluye una propuesta de administración segura y un plan de auditoría.

## Resumen

La segmentación limita movimientos entre sistemas. VLAN, subredes, DMZ, ACL y firewalls permiten crear zonas con reglas específicas. La auditoría y la gestión de cambios mantienen la arquitectura coherente y evitan que las excepciones se conviertan en puertas abiertas permanentes.

## Autoevaluación

1. ¿Qué problema reduce la segmentación?
2. ¿Una VLAN garantiza por sí sola el aislamiento?
3. ¿Qué función cumple una DMZ?
4. ¿Qué diferencia existe entre zona interna y zona de gestión?
5. ¿Qué propone el enfoque Zero Trust?
6. ¿Qué es una ACL?
7. ¿Qué riesgo supone un punto único de fallo?
8. ¿Qué debe comprobarse en una auditoría de firewall?
9. ¿Por qué es necesaria una copia de configuración?
10. ¿Qué fases debe incluir un cambio controlado?
