---
modulo: MF0486_3
jornada: 6
titulo: Diseño de segmentación y auditoría de cortafuegos
tipo: practica-alumnado
estado: preparado
duracion_orientativa: 2-3 horas
---

# Práctica 6. Segmentación y auditoría de cortafuegos

## Objetivos

- Diseñar zonas de seguridad y VLAN.
- Separar redes según su función.
- Analizar reglas débiles.
- Elaborar hallazgos de auditoría.

## Parte A. Práctica guiada: segmentar una empresa

### Escenario

Una empresa tiene una única red `192.168.1.0/24` donde conviven:
- 15 ordenadores de empleados.
- 2 servidores.
- 1 impresora de red.
- 1 punto de acceso Wi-Fi para visitantes.
- 2 equipos de administración de sistemas.

### Paso 1. Proponer zonas

Diseña al menos cuatro zonas:
- Usuarios.
- Servidores.
- Invitados.
- Gestión.

Puedes añadir una zona para impresoras o copias si lo justificas.

### Paso 2. Asignar VLAN y subredes

Utiliza una tabla:

| VLAN | Zona | Subred propuesta | Equipos |
|---:|---|---|---|

Utiliza subredes privadas sin solapamiento. Explica qué dispositivo realizará el encaminamiento entre VLAN.

### Paso 3. Definir comunicaciones

Completa una matriz donde indiques si cada zona puede iniciar comunicaciones con las demás. Justifica los permisos necesarios.

Ejemplo: invitados pueden acceder a Internet, pero no a servidores ni gestión.

### Paso 4. Crear reglas básicas

Redacta al menos ocho reglas entre zonas. Aplica mínimo privilegio y denegación por defecto.

### Paso 5. Auditar reglas defectuosas

Analiza estas reglas ficticias:
1. Cualquier origen puede acceder a cualquier destino.
2. Invitados pueden acceder a la VLAN de gestión.
3. SSH está permitido desde Internet.
4. Existe una regla temporal que lleva dos años activa.
5. No se registran cambios administrativos.

Para cada una, indica hallazgo, riesgo, prioridad y recomendación.

## Parte B. Ejercicio completo: red de una empresa multiservicio

### Enunciado

Una empresa de 35 trabajadores dispone de:
- Red de administración.
- Red de usuarios.
- Red de servidores.
- Red Wi-Fi de invitados.
- Red de dispositivos IoT (cámaras y sensores).
- Red de gestión de infraestructura.

La empresa publica una web y ofrece acceso remoto a personal autorizado. La dirección solicita una propuesta de segmentación y una auditoría de la configuración actual.

Se conocen estos problemas:
- La red Wi-Fi de invitados alcanza impresoras internas.
- Las cámaras pueden comunicarse con los equipos de usuarios.
- La administración de switches se realiza desde cualquier ordenador.
- Hay reglas de firewall sin descripción.
- No existe copia reciente de la configuración.
- No se ha documentado la DMZ de la web pública.

### Trabajo que debe entregarse

1. Diagrama lógico de la nueva arquitectura.
2. Propuesta de VLAN y subredes para las seis zonas.
3. Matriz de comunicaciones entre zonas.
4. Reglas de firewall principales.
5. Diseño de acceso remoto seguro.
6. Identificación de al menos 8 hallazgos de auditoría.
7. Priorización y plan corrector.
8. Procedimiento de gestión de cambios.
9. Lista de evidencias que recopilaría el auditor.

### Condiciones

- Debe existir una zona o mecanismo equivalente para servicios públicos.
- La red de gestión debe estar restringida.
- IoT e invitados no deben tener acceso general a la red corporativa.
- Debe justificarse cada comunicación permitida.

### Entrega

PDF `Practica06_Segmentacion_Auditoria_Apellidos.pdf`.

## Lista de comprobación

- [ ] Diagrama lógico.
- [ ] Seis VLAN/subredes.
- [ ] Matriz entre zonas.
- [ ] Reglas específicas.
- [ ] Acceso remoto seguro.
- [ ] Ocho hallazgos.
- [ ] Plan corrector.
- [ ] Gestión de cambios y evidencias.
