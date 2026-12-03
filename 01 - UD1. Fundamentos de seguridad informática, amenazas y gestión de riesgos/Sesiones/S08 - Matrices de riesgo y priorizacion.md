# S08 – Matrices de riesgo y priorización

**Certificado:** MF0486_3 – Seguridad en equipos informáticos  
**Unidad:** Fundamentos de seguridad informática y gestión de riesgos  
**Duración orientativa:** 55 minutos

## 1. Objetivos

- Comprender los conceptos de probabilidad e impacto.
- Utilizar una matriz de riesgos.
- Calcular un nivel de riesgo mediante una escala didáctica.
- Interpretar los resultados y establecer prioridades.
- Justificar por qué dos riesgos con la misma probabilidad pueden tener prioridades diferentes.

## 2. Probabilidad e impacto

Para priorizar riesgos se suelen estudiar dos factores:

**Probabilidad:** posibilidad de que ocurra un escenario durante un periodo determinado.

**Impacto:** gravedad de las consecuencias si el escenario ocurre.

Un incidente muy probable puede tener consecuencias pequeñas. Otro incidente poco probable puede provocar daños enormes.

Ejemplo:

- La caída ocasional de una impresora puede ser frecuente, pero su impacto suele ser bajo.
- Un incendio en una sala de servidores puede ser poco frecuente, pero su impacto puede ser crítico.

## 3. Escalas de valoración

Para realizar un ejercicio utilizaremos una escala de 1 a 5.

### Probabilidad

| Valor | Nivel | Descripción orientativa |
|---:|---|---|
| 1 | Muy baja | Muy improbable |
| 2 | Baja | Poco probable |
| 3 | Media | Puede ocurrir |
| 4 | Alta | Es probable |
| 5 | Muy alta | Se espera que ocurra con frecuencia |

### Impacto

| Valor | Nivel | Descripción orientativa |
|---:|---|---|
| 1 | Muy bajo | Efectos mínimos |
| 2 | Bajo | Interrupción o daño limitado |
| 3 | Medio | Afecta a una actividad relevante |
| 4 | Alto | Pérdidas o interrupción importantes |
| 5 | Crítico | Puede comprometer la actividad de la organización |

Estas escalas son un modelo simplificado para aprender. En un análisis real, la organización debe definir criterios adaptados a su contexto.

## 4. Cálculo orientativo del nivel de riesgo

Para esta actividad utilizaremos la fórmula:

**Riesgo = Probabilidad × Impacto**

Como ambos valores van de 1 a 5, el resultado estará entre 1 y 25.

| Resultado | Nivel didáctico |
|---:|---|
| 1–4 | Bajo |
| 5–9 | Moderado |
| 10–16 | Alto |
| 17–25 | Crítico |

Esta multiplicación es una herramienta didáctica de priorización. No debe confundirse con todos los métodos de cálculo utilizados en metodologías profesionales.

### Ejemplo

Una empresa estima que un ataque de phishing tiene:

- Probabilidad: 4.
- Impacto: 4.

Cálculo:

Riesgo = 4 × 4 = 16

El resultado corresponde a un nivel alto.

Otro escenario, como la avería de una impresora auxiliar, puede tener probabilidad 5 e impacto 1:

Riesgo = 5 × 1 = 5

Aunque la avería sea más probable, su prioridad puede ser menor por su impacto limitado.

## 5. Matriz de riesgos

La matriz cruza probabilidad e impacto para representar visualmente la prioridad.

| Probabilidad \ Impacto | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 5 – Muy alta | 5 | 10 | 15 | 20 | 25 |
| 4 – Alta | 4 | 8 | 12 | 16 | 20 |
| 3 – Media | 3 | 6 | 9 | 12 | 15 |
| 2 – Baja | 2 | 4 | 6 | 8 | 10 |
| 1 – Muy baja | 1 | 2 | 3 | 4 | 5 |

La matriz ayuda a ordenar los riesgos, pero no sustituye al análisis. Hay que documentar los motivos de cada valoración.

## 6. Riesgo inherente y riesgo residual

**Riesgo inherente:** nivel de riesgo antes de considerar las medidas de seguridad existentes.

**Riesgo residual:** nivel de riesgo que permanece después de aplicar controles.

Ejemplo:

Una empresa estima el riesgo de pérdida de información con probabilidad 4 e impacto 5.

Riesgo inherente: 4 × 5 = 20.

Implanta copias de seguridad automáticas, externas y pruebas de restauración. Tras revisar el escenario, estima que la probabilidad de pérdida definitiva baja a 2 y el impacto a 3.

Riesgo residual estimado: 2 × 3 = 6.

Las medidas reducen el riesgo, pero no garantizan que desaparezca.

## 7. Registro de riesgos

Los resultados deben documentarse en un registro.

| ID | Escenario | Probabilidad | Impacto | Nivel | Responsable |
|---|---|---:|---:|---:|---|
| R-01 | Phishing | 4 | 4 | 16 | Sistemas |
| R-02 | Avería de impresora | 5 | 1 | 5 | Administración |
| R-03 | Pérdida del servidor | 2 | 5 | 10 | Sistemas |

Un registro real puede incluir también activos afectados, controles existentes, tratamiento previsto, fecha de revisión y estado.

## 8. Cómo priorizar

Al ordenar riesgos conviene:

1. Atender primero los riesgos críticos.
2. Revisar los riesgos altos y planificar su tratamiento.
3. Establecer controles proporcionados para riesgos moderados.
4. Documentar y revisar los riesgos bajos.
5. Tener en cuenta obligaciones legales, contratos y consecuencias para las personas, aunque la puntuación numérica sea reducida.

Un riesgo no debe ignorarse únicamente porque su puntuación sea baja.

## 9. Actividades

### Actividad 1. Calcula y clasifica

Calcula el nivel de riesgo con la fórmula indicada y clasifica el resultado:

| Escenario | Probabilidad | Impacto |
|---|---:|---:|
| Phishing a empleados | 4 | 4 |
| Avería de impresora auxiliar | 5 | 1 |
| Robo de portátil con datos | 3 | 4 |
| Caída del servidor principal | 2 | 5 |
| Borrado accidental de archivos | 3 | 3 |

### Actividad 2. Construye una matriz

Una empresa ha identificado estos escenarios:

- Contraseña débil en una cuenta administrativa: probabilidad 4, impacto 5.
- Corte eléctrico breve: probabilidad 3, impacto 2.
- Ransomware en el servidor: probabilidad 3, impacto 5.
- Pérdida de un ratón: probabilidad 2, impacto 1.

Crea una tabla con puntuación, nivel y orden de prioridad. Justifica el orden.

### Actividad 3. Riesgo residual

Una organización estima un riesgo inicial con probabilidad 4 e impacto 5. Tras implantar controles, estima probabilidad 2 e impacto 3.

1. Calcula ambos niveles.
2. Explica qué significa riesgo residual.
3. Indica por qué el riesgo no puede considerarse automáticamente eliminado.
