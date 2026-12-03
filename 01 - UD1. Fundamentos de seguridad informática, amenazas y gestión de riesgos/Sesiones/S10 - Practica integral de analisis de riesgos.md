# S10 – Práctica integral de análisis de riesgos

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Unidad:** Fundamentos de seguridad informática y gestión de riesgos  
**Duración orientativa:** 55 minutos

## 1. Objetivos

En esta práctica aplicarás los conceptos trabajados durante la semana:

- Identificación y clasificación de activos.
- Identificación de amenazas y vulnerabilidades.
- Valoración de probabilidad e impacto.
- Elaboración de una matriz de riesgos.
- Priorización de escenarios.
- Selección de medidas de tratamiento.
- Documentación de riesgos residuales.

## 2. Situación de partida

La empresa ficticia **OfiGestión Levante, S.L.** presta servicios administrativos y de asesoría a pequeñas empresas.

Dispone de:

- Un servidor local con carpetas compartidas.
- Una aplicación de gestión y facturación.
- Una base de datos de clientes.
- Ocho ordenadores de sobremesa.
- Dos portátiles utilizados fuera de la oficina.
- Una red Wi-Fi compartida.
- Un router con conexión a Internet.
- Un disco USB utilizado para algunas copias.
- Un servicio de correo electrónico en la nube.

La dirección ha solicitado una revisión inicial porque se han detectado varias debilidades:

1. El servidor no se actualiza desde hace varios meses.
2. Algunos empleados comparten usuario y contraseña.
3. El disco USB de copias permanece conectado al servidor.
4. Los portátiles no tienen cifrado de disco.
5. La red Wi-Fi utiliza una contraseña compartida por todo el personal.
6. No existe un procedimiento escrito para comunicar incidentes.
7. Todos los empleados pueden acceder a carpetas que no necesitan.
8. No se revisan los registros de acceso.

## 3. Trabajo que debes realizar

### Parte A. Inventario de activos

Identifica al menos ocho activos de la empresa.

Completa una tabla como esta:

| ID | Activo | Tipo | Responsable | Criticidad (1–5) | Justificación |
|---|---|---|---|---:|---|
| ACT-01 | | | | | |

Incluye activos de diferentes categorías: información, software, hardware, servicios, instalaciones o procedimientos.

### Parte B. Amenazas y vulnerabilidades

Identifica al menos seis amenazas y seis vulnerabilidades.

Después, relaciona cada amenaza con una o varias vulnerabilidades.

| Amenaza | Vulnerabilidad relacionada | Activo afectado |
|---|---|---|
| | | |

Recuerda: una amenaza es un posible suceso dañino; una vulnerabilidad es una debilidad que puede facilitarlo.

### Parte C. Registro de riesgos

Selecciona cinco escenarios de riesgo y documenta cada uno.

Utiliza esta estructura:

| ID | Activo | Amenaza | Vulnerabilidad | Consecuencia |
|---|---|---|---|---|
| R-01 | | | | |

### Parte D. Valoración y priorización

Valora cada escenario utilizando las escalas de la sesión S08:

- Probabilidad: de 1 a 5.
- Impacto: de 1 a 5.
- Riesgo = Probabilidad × Impacto.

Clasifica los resultados:

| Puntuación | Nivel |
|---:|---|
| 1–4 | Bajo |
| 5–9 | Moderado |
| 10–16 | Alto |
| 17–25 | Crítico |

Completa:

| ID | Escenario | Probabilidad | Impacto | Resultado | Nivel |
|---|---|---:|---:|---:|---|
| R-01 | | | | | |

Ordena los riesgos desde el que consideres más urgente hasta el menos urgente. Justifica tus decisiones.

### Parte E. Tratamiento de riesgos

Propón al menos una medida para cada uno de los cinco riesgos.

Indica:

- Medida propuesta.
- Tipo de control: preventivo, detectivo o correctivo/de recuperación.
- Naturaleza: técnica, organizativa o física.
- Riesgo que pretende reducir.
- Responsable de implantarla.

| ID | Medida | Función | Naturaleza | Responsable |
|---|---|---|---|---|
| R-01 | | | | |

### Parte F. Riesgo residual

Selecciona dos riesgos y estima cómo cambiarían sus valores después de implantar las medidas propuestas.

| ID | Riesgo inicial | Probabilidad residual | Impacto residual | Riesgo residual |
|---|---:|---:|---:|---:|
| R-01 | | | | |

Explica por qué el riesgo residual no tiene por qué ser cero.

## 4. Entregable

Entrega un documento con los siguientes apartados:

1. Inventario de activos.
2. Relación de amenazas y vulnerabilidades.
3. Registro de cinco riesgos.
4. Matriz de valoración y priorización.
5. Propuesta de tratamiento.
6. Estimación de riesgos residuales.
7. Conclusión: cuáles son los tres riesgos más importantes y por qué.

Utiliza tablas siempre que ayuden a presentar la información con claridad.

## 5. Criterios de calidad del trabajo

Se valorará que:

- Los activos estén correctamente identificados y clasificados.
- Se distinga entre amenaza y vulnerabilidad.
- Los escenarios de riesgo estén descritos de forma comprensible.
- Las valoraciones de probabilidad e impacto estén justificadas.
- La priorización sea coherente.
- Las medidas propuestas estén relacionadas con los riesgos.
- Se diferencie entre riesgo inicial y residual.
- El documento esté ordenado y utilice terminología técnica adecuada.

## 6. Preguntas de reflexión

1. ¿Qué riesgo podría paralizar por completo la actividad de OfiGestión Levante?
2. ¿Por qué mantener una copia conectada permanentemente puede ser peligroso ante un ransomware?
3. ¿Qué problema de seguridad genera compartir cuentas?
4. ¿Por qué cifrar los portátiles ayuda si uno de ellos es robado?
5. ¿Es suficiente instalar un antivirus para resolver los problemas descritos? Justifica tu respuesta.
