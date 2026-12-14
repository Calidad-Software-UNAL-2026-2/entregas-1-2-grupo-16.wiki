# Entrega 2 · Paso 3d — KPI de Proceso Crítico: Gestión de Riesgos

> **Tipo de documento:** página de trabajo del equipo correspondiente al proceso crítico de Gestión de Riesgos, elaborada a partir del molde `E2-03a-Molde-KPI-Proceso` y enlazada en `_Sidebar.md`.

---

## 1. Identificación del proceso

- **Proceso:** Gestión de Riesgos (*Risk Management* — ISO/IEC/IEEE 12207:2017, cláusula 6.3.4 / CMMI RSKM)
- **Caracterización en la Entrega 1:** [[07e-Proceso-Gestion-Riesgos]]
- **Por qué fue crítico:** De acuerdo con [[07a-Aplicacion-Normativa]], este proceso impacta simultáneamente **Calidad, Riesgos y Ruta crítica**. Es el único proceso que cubre el 100 % de los 16 riesgos identificados del proyecto (`[RSG-01]` a `[RSG-16]`), incluidos los cinco riesgos críticos (`[RSG-01]` fallo de OCR en escaneados, `[RSG-03]` incumplimiento de latencia menor a 3 segundos, `[RSG-07]` falta de usuarios con discapacidad visual en pruebas, `[RSG-12]` subestimación de esfuerzo de OCR/IA y `[RSG-14]` ambigüedad de requisitos 3 s vs. 2 s). Si el monitoreo y tratamiento de riesgos falla, dichos eventos se materializarían sin contención, afectando la calidad accesible de **ScreenReader**, desplazando actividades de la ruta crítica (`[ACT-12]`, `[ACT-13]`, `[ACT-14]`, `[ACT-16]`, `[ACT-18]`) y comprometiendo la reserva de contingencia de $22.061.403 COP.

---

## 2. Objetivo GQM

*"Analizar el proceso de Gestión de Riesgos con el propósito de controlarlo y mejorarlo con respecto a la oportunidad y efectividad en el tratamiento y monitoreo de los riesgos identificados, desde el punto de vista del Líder de Gestión de Riesgos y el equipo de proyecto, en el contexto del desarrollo del sistema asistivo ScreenReader."*

> **Objetivo:** Analizar el proceso de Gestión de Riesgos con el propósito de controlarlo y mejorarlo con respecto a la oportunidad y efectividad en la ejecución de acciones de mitigación, el monitoreo de disparadores y la identificación temprana de nuevos riesgos, desde el punto de vista del Líder de Gestión de Riesgos y el equipo de proyecto, en el contexto del desarrollo del sistema asistivo ScreenReader.

---

## 3. Preguntas

Las preguntas permiten juzgar el objetivo y se derivan de lo que hizo crítico al proceso en la Entrega 1. Indique de qué RNF, riesgo o actividad de la ruta crítica proviene cada una, con su número (por ejemplo, `#14`).

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Está el equipo ejecutando dentro de los plazos comprometidos las acciones preventivas de mitigación definidas para los riesgos críticos y altos? | Riesgos críticos `[RSG-01]`, `[RSG-03]`, `[RSG-07]`, `[RSG-12]`, `[RSG-14]` y actividades de ruta crítica `[ACT-12]` (Iteración 1), `[ACT-13]` (Iteración 2 Braille) y `[ACT-18]` (Pruebas de usabilidad SUS). |
| P2 | ¿Con qué frecuencia y puntualidad está revisando el equipo el tablero *Registro de Riesgos* y los disparadores observables al cierre de cada hito o iteración? | Actividad `[ACT-02]` (Gestión de riesgos y matriz cualitativa), riesgos de entorno/terceros `[RSG-07]` y `[RSG-09]`, y práctica específica CMMI SP 3.2 (monitoreo periódico del estado de cada riesgo). |
| P3 | ¿Qué proporción de los riesgos que se materializan durante el desarrollo fueron identificados y registrados previamente en la línea base antes de afectar la ruta crítica o la reserva de contingencia? | Actividad `[ACT-04]` (Presupuesto, contingencias y curva S — reserva de $22.061.403 COP), riesgos técnicos `[RSG-01]` y `[RSG-03]`, y tarea ISO/IEC/IEEE 12207:2017 6.3.4.3 e.3 (monitoreo continuo de nuevos riesgos). |

---

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| **KPI-1: Tasa de cumplimiento oportuno de acciones de mitigación de riesgos críticos y altos** | P1 | **(Acciones de mitigación cerradas a tiempo / Total de acciones de mitigación programadas) x 100**<br><br>**Definición operativa:** Se cuentan las acciones preventivas asociadas a riesgos con severidad mayor o igual a 10 (altos y críticos) marcadas como cerradas en GitHub Issues en o antes de su fecha límite, divididas entre el total de acciones de este nivel cuyo vencimiento estaba programado en el periodo evaluado. El dato se recolecta al cierre de cada hito o iteración desde la vista *Registro de Riesgos* de GitHub Projects. | Porcentaje (0% – 100%) | Mayor o igual al 90% | Menor al 75% | Según la política de respuesta obligatoria definida en [[07e-Proceso-Gestion-Riesgos]], los riesgos críticos y altos (puntaje mayor o igual a 10) no pueden aceptarse pasivamente. Se fija una meta de al menos 90% admitiendo un margen mínimo por gestiones administrativas con terceros (como convenios institucionales en `[RSG-07]`). Un valor menor al 75% indica que al menos una cuarta parte de las mitigaciones críticas está vencida, exponiendo directamente la ruta crítica (`[ACT-13]`, `[ACT-16]`, `[ACT-18]`). |
| **KPI-2: Cumplimiento de auditorías periódicas de disparadores de riesgo** | P2 | **(Revisiones de disparadores realizadas a tiempo / Total de revisiones planificadas) x 100**<br><br>**Definición operativa:** Se cuentan las revisiones formales de disparadores y actualizaciones de estado documentadas mediante comentarios trazables en los *issues* `[RSG-01]` a `[RSG-16]` en la fecha programada, divididas entre el total de puntos de control de riesgos planificados al cierre de cada hito o iteración. El dato se recolecta auditando el historial de comentarios de GitHub Issues. | Porcentaje (0% – 100%) | 100% | Menor al 85% | En un dominio asistivo donde un fallo de lectura deja al usuario sin canal alterno de verificación, el monitoreo continuo (ISO 6.3.4.3 e.1) es indispensable para activar planes de contingencia antes de que ocurra el impacto. Como las revisiones dependen exclusivamente de la disciplina interna del equipo, la meta es 100%; bajar de 85% evidencia pérdida de control en la gobernanza del proceso. |
| **KPI-3: Tasa de cobertura anticipada de riesgos materializados** | P3 | **(Eventos adversos previamente identificados / Total de eventos adversos ocurridos) x 100**<br><br>**Definición operativa:** Se cuentan los problemas o eventos adversos ocurridos durante la ejecución que ya contaban con un *issue* `[RSG-XX]` registrado y con plan de contingencia antes de manifestarse, divididos entre el total de eventos adversos ocurridos (previstos más emergentes). El dato se recolecta al cierre de cada iteración de desarrollo (`[ACT-12]` a `[ACT-14]`) y pruebas (`[ACT-16]`, `[ACT-18]`). | Porcentaje (0% – 100%) | Mayor o igual al 85% | Menor al 70% | Un buen análisis inicial (CMMI SP 2.1) debe anticipar la gran mayoría de problemas del dominio (como precisión OCR `[RSG-01]` o latencia `[RSG-03]`), dejando solo un margen máximo del 15% para imprevistos emergentes propios del desarrollo. Si menos del 70% de los problemas estaban previstos, significa que el análisis de riesgos fue superficial y la reserva de contingencia de $22.061.403 COP corre peligro de resultar insuficiente. |