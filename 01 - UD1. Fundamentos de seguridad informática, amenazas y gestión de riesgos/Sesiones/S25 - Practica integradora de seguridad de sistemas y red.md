# S25 – Práctica integradora: seguridad de sistemas y red

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Bloque:** Protección lógica, hardening y cortafuegos  
**Duración orientativa:** 55 minutos

## 1. Objetivos

En esta práctica aplicarás los contenidos trabajados sobre:
- Protección de datos.
- Seguridad lógica.
- Usuarios y permisos.
- Servicios, puertos y protocolos.
- Superficie de ataque.
- Hardening.
- Actualizaciones.
- Cortafuegos.

## 2. Escenario

La empresa ficticia **Comercial Turia, S.L.** tiene una oficina con quince trabajadores y una pequeña infraestructura informática.

Su red dispone de:
- Un router conectado a Internet.
- Un firewall.
- Un servidor web para la página corporativa.
- Un servidor de aplicaciones.
- Una base de datos con información de clientes.
- Diez ordenadores de sobremesa.
- Cinco portátiles.
- Una red Wi-Fi de empleados.
- Una red Wi-Fi de invitados.
- Un servicio de administración remota.

Durante una revisión inicial se detectan estas situaciones:

1. El acceso SSH al servidor está permitido desde cualquier dirección de Internet.
2. La base de datos acepta conexiones desde toda la red de usuarios.
3. Los empleados utilizan cuentas con permisos administrativos locales.
4. Los portátiles no tienen cifrado de disco.
5. El servidor de aplicaciones tiene actualizaciones pendientes.
6. La red de invitados puede alcanzar algunos equipos internos.
7. No existe un inventario actualizado de servicios.
8. Las reglas del firewall no están documentadas.
9. Los permisos de la carpeta de clientes son iguales para todos.
10. No existe un procedimiento claro para comunicar incidentes.

## 3. Parte A. Identificación de activos

Identifica al menos ocho activos. Incluye información, aplicaciones, equipos, servicios y elementos de red.

| ID | Activo | Tipo | Información o función | Criticidad |
|---|---|---|---|---|
| ACT-01 | | | | |

Justifica la criticidad asignada.

## 4. Parte B. Servicios y exposición

Identifica los servicios que probablemente necesita la infraestructura.

Completa:

| Servicio | Equipo | Puerto/protocolo habitual | Exposición necesaria |
|---|---|---|---|
| Web HTTPS | | TCP 443 | |
| SSH | | TCP 22 | |
| Base de datos | | Según producto | |
| Administración remota | | Según tecnología | |

Indica qué servicios deben ser públicos, internos o accesibles únicamente desde la red de administración. No supongas que un puerto concreto es obligatorio: justifica la función y comprueba la configuración real.

## 5. Parte C. Riesgos y debilidades

Selecciona seis problemas del escenario y explica:

- Activo afectado.
- Amenaza.
- Vulnerabilidad o debilidad.
- Posible impacto.
- Prioridad estimada.

| Problema | Activo | Amenaza | Debilidad | Impacto |
|---|---|---|---|---|

## 6. Parte D. Propuesta de hardening

Diseña un plan de fortalecimiento que incluya al menos ocho acciones.

Clasifícalas en:
- Cuentas y permisos.
- Actualizaciones.
- Servicios.
- Red.
- Protección de datos.
- Registros y monitorización.

Indica qué riesgo reduce cada acción y cómo comprobarías que se ha aplicado correctamente.

## 7. Parte E. Política de firewall

Diseña una propuesta de reglas para separar:
- Internet.
- Servidores públicos.
- Red interna de empleados.
- Red de invitados.
- Red de administración.

Completa una tabla:

| Origen | Destino | Servicio | Acción | Justificación |
|---|---|---|---|---|

Incluye al menos:
- Acceso público a la web.
- Acceso administrativo restringido.
- Comunicación entre aplicación y base de datos.
- Bloqueo de invitados hacia servidores internos.
- Restricción de conexiones innecesarias.

Aplica el principio de denegación por defecto, permitiendo únicamente los flujos justificados.

## 8. Parte F. Protección de datos

La base de datos contiene nombres, direcciones, teléfonos y datos de facturación de clientes.

Propón medidas para:
- Limitar quién puede consultar los datos.
- Proteger la información almacenada.
- Proteger las comunicaciones.
- Registrar accesos relevantes.
- Gestionar una posible brecha de datos personales.
- Eliminar o conservar la información de acuerdo con las finalidades y obligaciones aplicables.

## 9. Parte G. Plan de implantación

Ordena las medidas propuestas en fases:

1. Acciones urgentes para reducir la exposición.
2. Cambios técnicos planificados.
3. Formación y procedimientos.
4. Verificación y revisión periódica.

Para cada fase indica responsable, prioridad y criterio de comprobación.

## 10. Entregable

Entrega un documento que contenga:

1. Inventario de activos.
2. Inventario de servicios y exposición.
3. Análisis de seis riesgos.
4. Plan de hardening.
5. Política propuesta de firewall.
6. Medidas de protección de datos.
7. Plan de implantación.

## 11. Reflexión final

Responde:

1. ¿Por qué no es suficiente instalar un firewall?
2. ¿Qué problema genera permitir SSH desde cualquier dirección?
3. ¿Por qué la base de datos no debería aceptar conexiones de toda la red?
4. ¿Qué aporta el cifrado de disco en los portátiles?
5. ¿Por qué es necesario documentar y revisar las reglas?
6. ¿Qué medidas reducen la posibilidad de que un incidente técnico se convierta en una brecha de datos personales?
