# Entrega 2 · Paso 3c — KPI de Proceso Crítico: Validación

> **Tipo de documento:** página de trabajo del equipo correspondiente al proceso crítico de Validación, elaborada a partir del molde [E2-03a-Molde-KPI-Proceso](E2-03a-Molde-KPI-Proceso) (que se conserva intacto) y enlazada en `_Sidebar.md`.

---

## 1. Identificación del proceso

- **Proceso:** Validación (*Validation* — ISO/IEC/IEEE 12207:2017, cláusula 6.4.11 / CMMI VAL)
- **Caracterización en la Entrega 1:** [07c-Proceso-Validacion](07c-Proceso-Validacion)
- **Por qué fue crítico:** De acuerdo con [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa), es el único proceso que contrasta **ScreenReader** con usuarios reales con discapacidad visual y el que cierra la ruta crítica del proyecto (`[ACT-18]` `#96`, ver [08a-PMP](08a-PMP), sección 5.2). Sus criterios de salida están anclados a dos RNF medibles: `[RNF-06]` (`#68`, SUS > 68 y satisfacción > 85 %) y `[RNF-10]` (`#72`, estabilidad mediante pruebas de estrés). Depende del riesgo crítico `[RSG-07]` (no contar con usuarios con discapacidad visual para las pruebas) y del riesgo `[RSG-15]` (no alcanzar SUS > 68 ni satisfacción > 85 %). Un fallo aquí se detecta tarde, cuando corregir es más costoso y ya no hay margen para reabrir la ruta crítica.
- **Alcance del control:** Este KPI mide **el proceso de validación** (cobertura de criterios, cumplimiento del plan de sesiones y gestión de anomalías), no el producto. Los resultados de producto documentados en la caracterización (SUS 76,5 y satisfacción 90 % con 5 usuarios) son evidencia de una ejecución de validación, pero **no son mediciones de estos KPI de proceso** ni se usan como línea base de proceso.

---

## 2. Objetivo GQM

*"Analizar el proceso de Validación con el propósito de controlarlo y mejorarlo con respecto a la cobertura de los criterios de aceptación, la disponibilidad oportuna de usuarios reales y el cierre verificado de las anomalías detectadas, desde el punto de vista del Líder de Validación y del equipo de proyecto, en el contexto del desarrollo del sistema asistivo ScreenReader."*

> **Objetivo:** Analizar el proceso de Validación con el propósito de controlarlo y mejorarlo con respecto a la cobertura de los criterios de aceptación de la línea base, el cumplimiento del plan de sesiones con usuarios reales y el cierre verificado de las anomalías críticas y mayores antes del cierre de la ruta crítica, desde el punto de vista del Líder de Validación y del equipo de proyecto, en el contexto del desarrollo del sistema asistivo ScreenReader.

---

## 3. Preguntas

Las preguntas se derivan de lo que hizo crítico al proceso en la Entrega 1: los RNF de usabilidad y estrés, el riesgo de acceso a usuarios reales y el cierre de la ruta crítica.

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Qué proporción de los criterios de aceptación seleccionados para validación se ejecuta con al menos un usuario real y queda registrada con evidencia objetiva? | `[RNF-06]` (`#68`, SUS > 68 y satisfacción > 85 %), `[RNF-10]` (`#72`, pruebas de estrés), los 38 RF y 16 RNF de la línea base ([07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos)) y la tarea ISO/IEC/IEEE 12207:2017 6.4.11.3 b.2. |
| P2 | ¿Se ejecutan las sesiones de validación en las fechas previstas y con la muestra planificada de usuarios reales con discapacidad visual? | Riesgo crítico `[RSG-07]` (`#RSG-07`, acceso a usuarios con discapacidad visual), riesgo `[RSG-15]` (`#RSG-15`, no alcanzar los umbrales de usabilidad) y actividad `[ACT-18]` (`#96`, pruebas de usabilidad SUS), que cierra la ruta crítica. |
| P3 | ¿Qué proporción de las anomalías críticas y mayores detectadas en validación se cierra y se re-verifica antes del hito de cierre? | Tarea ISO/IEC/IEEE 12207:2017 6.4.11.3 c.1 (revisar resultados y anomalías con acciones de seguimiento), práctica CMMI VAL SP 2.2 (analizar los resultados) y `[RSG-15]` (`#RSG-15`); la caracterización [07c-Proceso-Validacion](07c-Proceso-Validacion) registra hallazgos menores de comandos de voz que quedaron como acción de seguimiento. |

---

## 4. KPI

> **Naturaleza de los valores.** Las metas y los umbrales de esta página son **valores objetivo propuestos para el control del proceso**, no resultados medidos. Esta entrega define qué se medirá, cómo, con qué fuente y con qué frecuencia; no reporta valores observados de estos KPI. Los resultados de producto documentados en [07c-Proceso-Validacion](07c-Proceso-Validacion) (SUS 76,5 y satisfacción 90 %) pertenecen a la validación del producto y no sustituyen estos indicadores de proceso.

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral | Fuente y frecuencia |
|---|---|---|---|---|---|---|---|
| **KPI-1: Tasa de cobertura de criterios de aceptación validados con usuarios reales** | P1 | **(Criterios de aceptación validados con al menos un usuario real / Total de criterios de aceptación seleccionados para validación) × 100**<br><br>**Definición operativa:** El denominador es el conjunto de criterios de aceptación de los flujos críticos incluidos en el protocolo de validación (carga de PDF/Word/HTML, lectura por voz, contextualización IA, navegación y línea Braille), no los 54 requisitos completos. Un criterio cuenta como validado cuando aparece en el guion de la sesión, se ejecuta con al menos un usuario real y queda registrado en el acta con el resultado observable (cumple / no cumple) y la evidencia asociada. Un criterio ejecutado solo por el equipo, sin usuario real, no cuenta. | Porcentaje (0 %–100 %) | 100 % | < 90 % | `[RNF-06]` (`#68`) y `[RNF-10]` (`#72`) son criterios de salida no negociables y la validación es el único proceso que los contrasta con usuarios reales. La meta es 100 % porque cada criterio seleccionado en el protocolo debe tener evidencia de uso real; el umbral de 90 % detecta que la sesión se está ejecutando de forma parcial, por ejemplo por falta de tiempo o por omitir un flujo crítico. No se exige cubrir los 54 requisitos porque la validación se concentra en los flujos críticos, tal como quedó definido en [07c-Proceso-Validacion](07c-Proceso-Validacion) (SP 1.1). | Protocolo de validación, guiones de sesión y actas con evidencia, contrastados con la matriz de criterios de aceptación. Se calcula por sesión y se consolida al cierre de cada hito. |
| **KPI-2: Tasa de cumplimiento del plan de sesiones y participantes de validación** | P2 | **(Participaciones de usuarios ejecutadas en la fecha prevista / Participaciones planificadas en el periodo) × 100**<br><br>**Definición operativa:** La unidad de conteo es la **participación** de un usuario con discapacidad visual en una sesión de validación (no la jornada completa), porque el plan de referencia es de 5 usuarios en dos sesiones de campo ([07c-Proceso-Validacion](07c-Proceso-Validacion)) y con solo 2 jornadas el indicador únicamente podría tomar los valores 0 %, 50 % o 100 %. Una participación cuenta como cumplida cuando el usuario asignado en el protocolo ejecuta el guion completo dentro de la ventana planificada (± 2 días hábiles). Se registran por separado las causas de incumplimiento (usuario que no asiste, institución que no confirma, entorno no disponible) para distinguir un problema de reclutamiento de uno de ejecución. Con 5 participaciones, el indicador toma valores en pasos de 20 %. | Porcentaje (0 %–100 %) | 100 % (5 de 5) | < 80 % (menos de 4 de 5) | `[RSG-07]` (`#29`) es un riesgo crítico: sin usuarios reales no hay validación posible, y `[RSG-15]` (`#37`) solo puede detectarse después de ejecutar las sesiones. La meta es 100 % porque la muestra planificada ya es la mínima razonable para un SUS (5 usuarios). Se tolera perder **una** participación (80 %) porque la sesión puede reprogramarse dentro de la ventana de `[ACT-18]` (`#96`); por debajo de 80 % quedan 3 usuarios o menos, el puntaje SUS deja de ser representativo y el cierre de la ruta crítica está en riesgo. La ventana de ± 2 días hábiles evita penalizar ajustes operativos menores. | Calendario de validación, actas de sesión y registro de participantes (con consentimiento y datos anonimizados). Se calcula por sesión y se consolida al cierre de cada hito. |
| **KPI-3: Tasa de cierre verificado de anomalías críticas y mayores de validación** | P3 | **(Anomalías críticas y mayores cerradas y re-verificadas antes del hito de cierre / Total de anomalías críticas y mayores detectadas en validación) × 100**<br><br>**Definición operativa:** Se clasifican las anomalías detectadas en las sesiones como críticas (bloquean una tarea o el uso autónomo), mayores (degradan la experiencia o incumplen un criterio de aceptación) o menores (observaciones de ajuste fino). Una anomalía cuenta como cerrada solo si el issue registra la corrección, la prueba de re-verificación y la aceptación del responsable de validación. Las anomalías menores se registran y siguen su propio flujo, pero no entran en el numerador ni en el denominador. Si no se detectan anomalías críticas ni mayores, el KPI se reporta como **N/A**, no como 100 %. | Porcentaje (0 %–100 %) | 100 % | < 85 % | La tarea ISO 6.4.11.3 c.1 exige revisar anomalías y acciones de seguimiento, y CMMI VAL SP 2.2 exige analizar los resultados antes de declarar la validación cerrada. La meta es 100 % porque una anomalía crítica abierta impide afirmar que el sistema cumple su uso previsto; el umbral de 85 % permite detectar que más de una de cada siete anomalías relevantes se está cerrando sin re-verificación. [07c-Proceso-Validacion](07c-Proceso-Validacion) documenta dos hallazgos menores con acción de seguimiento; si un hallazgo menor escala a mayor o crítico, entra en el indicador y exige re-verificación antes del cierre. | Registro de anomalías de validación en GitHub Issues, actas de sesión y evidencia de re-prueba. Se calcula por sesión y se consolida antes de cerrar cada hito. |

---

## 5. Trazabilidad, alcance y relación con el Paso 5

| KPI | Origen en la Entrega 1 | Evidencia documental |
|---|---|---|
| KPI-1 | `[RNF-06]` (`#68`), `[RNF-10]` (`#72`) y criterios de aceptación de la línea base | [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa) (tabla 1.1 y sección 2), [07c-Proceso-Validacion](07c-Proceso-Validacion) (SP 1.1 y SP 1.3), [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos) (38 RF y 16 RNF) |
| KPI-2 | `[RSG-07]`, `[RSG-15]` y `[ACT-18]` (`#96`) | [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa) (tabla 1.2), [07c-Proceso-Validacion](07c-Proceso-Validacion) (5 usuarios y dos sesiones de campo), [08a-PMP](08a-PMP) (sección 5.2) |
| KPI-3 | ISO 6.4.11.3 c.1, CMMI VAL SP 2.2 y `[RSG-15]` | [07c-Proceso-Validacion](07c-Proceso-Validacion) (análisis de resultados y acción de seguimiento por comandos de voz) |

- **Relación con el Paso 5:** **PC-03 (rutina semanal de riesgos)** mantiene visible `[RSG-07]` (`#29`) y alimenta de forma indirecta KPI-2 al anticipar la disponibilidad de usuarios e instituciones. **PC-04 (retrospectiva)** convierte los hallazgos de validación en acciones con dueño y fecha y alimenta de forma indirecta KPI-3, aunque no sustituye la re-verificación. Ambas relaciones son las mismas que declara [E2-05a-Practicas-Mejora-Continua](E2-05a-Practicas-Mejora-Continua). KPI-1 no tiene una práctica con impacto declarado: se controla con el protocolo de validación de [07c-Proceso-Validacion](07c-Proceso-Validacion).
- **Relación con el PDCA:** Si KPI-1, KPI-2 o KPI-3 cruzan su umbral, el equipo abre un ciclo PDCA como el de [E2-04a-Ciclo-PDCA](E2-04a-Ciclo-PDCA), analiza la causa raíz y estandariza la acción en el protocolo de validación.
- **No duplicación:** Este KPI no mide el producto ni la calidad en uso. El cumplimiento de latencia, disponibilidad, SUS o satisfacción pertenece a los Pasos 1 y 2; aquí se mide si el equipo planifica, ejecuta y cierra la validación de forma controlada.

---

## 6. Referencias

- **ISO/IEC/IEEE 12207:2017:** Validación (6.4.11).
- **CMMI-DEV v1.3:** VAL (SG 1 y SG 2; SP 1.1–1.3 y SP 2.1–2.2), en el marco de **GG 2**.
- **Páginas internas:** [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa), [07c-Proceso-Validacion](07c-Proceso-Validacion), [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos), [E2-01a-Seleccion-Caracteristicas](E2-01a-Seleccion-Caracteristicas), [E2-03a-Molde-KPI-Proceso](E2-03a-Molde-KPI-Proceso), [E2-04a-Ciclo-PDCA](E2-04a-Ciclo-PDCA), [E2-05a-Practicas-Mejora-Continua](E2-05a-Practicas-Mejora-Continua) y [08a-PMP](08a-PMP).
  