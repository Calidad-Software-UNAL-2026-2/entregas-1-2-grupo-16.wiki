# Entrega 2 · Paso 3d — KPI de Proceso Crítico: Gestión de Riesgos

> **Tipo de documento:** página de trabajo del equipo correspondiente al proceso crítico de Gestión de Riesgos, elaborada a partir del molde [E2-03a-Molde-KPI-Proceso](E2-03a-Molde-KPI-Proceso) (que se conserva intacto) y enlazada en `_Sidebar.md`.

---

## 1. Identificación del proceso

- **Proceso:** Gestión de Riesgos (*Risk Management* — ISO/IEC/IEEE 12207:2017, cláusula 6.3.4 / CMMI RSKM)
- **Caracterización en la Entrega 1:** [07e-Proceso-Gestion-Riesgos](07e-Proceso-Gestion-Riesgos)
- **Por qué fue crítico:** De acuerdo con [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa), este proceso impacta simultáneamente **Calidad, Riesgos y Ruta crítica**. Es el único proceso que cubre el 100 % de los 16 riesgos identificados del proyecto (`[RSG-01]` a `[RSG-16]`), incluidos los cinco riesgos críticos (`[RSG-01]` fallo de OCR en escaneados, `[RSG-03]` incumplimiento de latencia menor a 3 segundos, `[RSG-07]` falta de usuarios con discapacidad visual en pruebas, `[RSG-12]` subestimación de esfuerzo de OCR/IA y `[RSG-14]` ambigüedad de requisitos 3 s vs. 2 s). Si el monitoreo y tratamiento de riesgos falla, dichos eventos se materializarían sin contención, afectando la calidad accesible de **ScreenReader**, desplazando actividades de la ruta crítica (`[ACT-12]` `#90`, `[ACT-13]` `#91`, `[ACT-14]` `#92`, `[ACT-16]` `#94`, `[ACT-18]` `#96`) y comprometiendo la reserva de contingencia de $22.061.403 COP (`[ACT-04]` `#82`).
- **Alcance del control:** Este KPI mide **el proceso de gestión, monitoreo y mitigación de riesgos**, no el desempeño técnico del producto. La latencia o estabilidad del software se miden en el Paso 1 ([E2-01a-Seleccion-Caracteristicas](E2-01a-Seleccion-Caracteristicas)) y en el Paso 2 ([E2-02a-Calidad-En-Uso](E2-02a-Calidad-En-Uso)); aquí se controla si el equipo ejecuta a tiempo sus mitigaciones, audita disparadores y anticipa amenazas antes de que impacten el proyecto.

---

## 2. Objetivo GQM

*"Analizar el proceso de Gestión de Riesgos con el propósito de controlarlo y mejorarlo con respecto a la oportunidad y efectividad en el tratamiento y monitoreo de los riesgos identificados, desde el punto de vista del Líder de Gestión de Riesgos y el equipo de proyecto, en el contexto del desarrollo del sistema asistivo ScreenReader."*

> **Objetivo:** Analizar el proceso de Gestión de Riesgos con el propósito de controlarlo y mejorarlo con respecto a la oportunidad en la ejecución de acciones de mitigación, el monitoreo periódico de disparadores y la identificación temprana de nuevos riesgos antes de afectar la ruta crítica o la reserva de contingencia, desde el punto de vista del Líder de Gestión de Riesgos y el equipo de proyecto, en el contexto del desarrollo del sistema asistivo ScreenReader.

---

## 3. Preguntas

Las preguntas se derivan de lo que hizo crítico al proceso en la Entrega 1: los cinco riesgos críticos, el monitoreo continuo de disparadores y la protección del cronograma y de la reserva de contingencia.

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Está el equipo ejecutando dentro de los plazos comprometidos las acciones preventivas de mitigación definidas para los riesgos críticos y altos? | Riesgos críticos `[RSG-01]` (`#RSG-01`), `[RSG-03]` (`#RSG-03`), `[RSG-07]` (`#RSG-07`), `[RSG-12]` (`#RSG-12`), `[RSG-14]` (`#RSG-14`) y actividades de ruta crítica `[ACT-12]` (`#90`), `[ACT-13]` (`#91`) y `[ACT-18]` (`#96`). |
| P2 | ¿Con qué frecuencia y puntualidad está revisando el equipo el tablero *Registro de Riesgos* y los disparadores observables al cierre de cada hito o iteración? | Actividad `[ACT-02]` (`#80`, Gestión de riesgos y matriz cualitativa), riesgos de entorno/terceros `[RSG-07]` (`#RSG-07`) y `[RSG-09]` (`#RSG-09`), y práctica específica CMMI RSKM SP 3.2 (monitoreo periódico del estado de cada riesgo). |
| P3 | ¿Qué proporción de los riesgos que se materializan durante el desarrollo fueron identificados y registrados previamente en la línea base antes de afectar la ruta crítica o la reserva de contingencia? | Actividad `[ACT-04]` (`#82`, Presupuesto, contingencias y curva S — reserva de $22.061.403 COP), riesgos técnicos `[RSG-01]` (`#RSG-01`) y `[RSG-03]` (`#RSG-03`), y tarea ISO/IEC/IEEE 12207:2017 6.3.4.3 e.3 (monitoreo continuo de nuevos riesgos). |

---

## 4. KPI

> **Naturaleza de los valores.** Las metas y los umbrales de esta página son **valores objetivo propuestos para el control del proceso**, no resultados medidos. Esta entrega define qué se medirá, cómo, con qué fuente y con qué frecuencia; no reporta valores observados de estos KPI.

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral | Fuente y frecuencia |
|---|---|---|---|---|---|---|---|
| **KPI-1: Tasa de cumplimiento oportuno de acciones de mitigación de riesgos críticos y altos** | P1 | **(Acciones de mitigación cerradas a tiempo / Total de acciones de mitigación programadas) × 100**<br><br>**Definición operativa:** Se cuentan las acciones preventivas asociadas a riesgos con severidad mayor o igual a 10 (altos y críticos) marcadas como cerradas en GitHub Issues en o antes de su fecha límite, divididas entre el total de acciones de este nivel cuyo vencimiento estaba programado en el periodo evaluado. El dato se recolecta al cierre de cada hito o iteración desde la vista *Registro de Riesgos* de GitHub Projects. | Porcentaje (0 %–100 %) | >= 90 % | < 75 % | Según la política de respuesta obligatoria definida en [07e-Proceso-Gestion-Riesgos](07e-Proceso-Gestion-Riesgos), los riesgos críticos y altos (puntaje $\ge 10$) no pueden aceptarse pasivamente. Se fija una meta de al menos 90 % admitiendo un margen mínimo por gestiones administrativas con terceros (como convenios institucionales en `[RSG-07]`). Un valor menor al 75 % indica que al menos una cuarta parte de las mitigaciones críticas está vencida, exponiendo directamente la ruta crítica (`#90`, `#91`, `#96`). | GitHub Issues `[RSG-XX]` y vista *Registro de Riesgos* de GitHub Projects. Se calcula al cierre de cada hito o iteración; consolidado mensual. |
| **KPI-2: Cumplimiento de auditorías periódicas de disparadores de riesgo** | P2 | **(Revisiones de disparadores realizadas a tiempo / Total de revisiones planificadas) × 100**<br><br>**Definición operativa:** Se cuentan las revisiones formales de disparadores y actualizaciones de estado documentadas mediante comentarios trazables en los issues `[RSG-01]` a `[RSG-16]` en la fecha programada, divididas entre el total de puntos de control de riesgos planificados al cierre de cada hito o iteración. El dato se recolecta auditando el historial de comentarios de GitHub Issues. | Porcentaje (0 %–100 %) | 100 % | < 85 % | En un dominio asistivo donde un fallo de lectura deja al usuario sin canal alterno de verificación, el monitoreo continuo (ISO 6.3.4.3 e.1) es indispensable para activar planes de contingencia antes de que ocurra el impacto. Como las revisiones dependen exclusivamente de la disciplina interna del equipo, la meta es 100 %; bajar de 85 % evidencia pérdida de control en la gobernanza del proceso (`#80`). | Historial de comentarios y actualización de campos en GitHub Issues `[RSG-01]` a `[RSG-16]`. Se calcula en cada punto de control de hito; consolidado mensual. |
| **KPI-3: Tasa de cobertura anticipada de riesgos materializados** | P3 | **(Eventos adversos previamente identificados / Total de eventos adversos ocurridos) × 100**<br><br>**Definición operativa:** Se cuentan los problemas o eventos adversos ocurridos durante la ejecución que ya contaban con un issue `[RSG-XX]` registrado y con plan de contingencia antes de manifestarse, divididos entre el total de eventos adversos ocurridos (previstos más emergentes). Si no se materializa ningún evento adverso en el periodo, el KPI se reporta como **N/A** y no como 100 %. El dato se recolecta al cierre de cada iteración de desarrollo (`#90` a `#92`) y pruebas (`#94`, `#96`). | Porcentaje (0 %–100 %) | >= 85 % | < 70 % | Un buen análisis inicial (CMMI RSKM SP 2.1) debe anticipar la gran mayoría de problemas del dominio (como precisión OCR `[RSG-01]` o latencia `[RSG-03]`), dejando solo un margen máximo del 15 % para imprevistos emergentes propios del desarrollo. Si menos del 70 % de los problemas estaban previstos, significa que el análisis de riesgos fue superficial y la reserva de contingencia de $22.061.403 COP (`#82`) corre peligro de resultar insuficiente o desfinanciada. | Registro de incidentes/problemas de iteración contrastado con los issues `[RSG-01]` a `[RSG-16]` en GitHub. Se calcula al cierre de cada iteración y prueba; consolidado mensual. |

---

## 5. Trazabilidad, alcance y relación con el Paso 5

| KPI | Origen en la Entrega 1 | Evidencia documental |
|---|---|---|
| KPI-1 | `[RSG-01]`, `[RSG-03]`, `[RSG-07]`, `[RSG-12]`, `[RSG-14]` y `[ACT-12]` (`#90`), `[ACT-13]` (`#91`), `[ACT-18]` (`#96`) | [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa) (tabla 1.2 y sección 2), [07e-Proceso-Gestion-Riesgos](07e-Proceso-Gestion-Riesgos) (estrategia de tratamiento obligatorio para severidad $\ge 10$) |
| KPI-2 | `[ACT-02]` (`#80`), `[RSG-07]`, `[RSG-09]` y CMMI RSKM SP 3.2 | [07e-Proceso-Gestion-Riesgos](07e-Proceso-Gestion-Riesgos) (monitoreo periódico de disparadores en *Registro de Riesgos*) |
| KPI-3 | `[ACT-04]` (`#82`), `[RSG-01]`, `[RSG-03]` e ISO 6.3.4.3 e.3 | [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S) (reserva de contingencia de $22.061.403 COP), [07e-Proceso-Gestion-Riesgos](07e-Proceso-Gestion-Riesgos) (identificación y cobertura de 16 riesgos) |

- **Relación con el Paso 5:** La práctica **PC-03 (rutina periódica de revisión de riesgos y disparadores)** alimenta directamente KPI-1 y KPI-2, asegurando que las mitigaciones se ejecuten en plazo y los disparadores se auditen en cada hito. **PC-04 (retrospectiva)** alimenta KPI-3 al incorporar lecciones aprendidas y riesgos emergentes al registro.
- **Relación con el PDCA:** Si KPI-1, KPI-2 o KPI-3 cruzan su umbral, el equipo abre un ciclo PDCA como el de [E2-04a-Ciclo-PDCA](E2-04a-Ciclo-PDCA), analiza la causa raíz y estandariza la acción en la definición del proceso.
- **No duplicación:** Este KPI no mide el producto ni la calidad en uso. El cumplimiento de latencia, disponibilidad o usabilidad pertenece a los Pasos 1 y 2; aquí se mide la capacidad del equipo para gestionar proactivamente los riesgos del proyecto.

---

## 6. Referencias

- **ISO/IEC/IEEE 12207:2017:** Gestión de Riesgos (6.3.4).
- **CMMI-DEV v1.3:** RSKM (SG 1, SG 2 y SG 3; SP 1.1–1.3, SP 2.1–2.2 y SP 3.1–3.2), en el marco de **GG 2**.
- **Páginas internas:** [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa), [07e-Proceso-Gestion-Riesgos](07e-Proceso-Gestion-Riesgos), [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S), [E2-01a-Seleccion-Caracteristicas](E2-01a-Seleccion-Caracteristicas), [E2-03a-Molde-KPI-Proceso](E2-03a-Molde-KPI-Proceso), [E2-04a-Ciclo-PDCA](E2-04a-Ciclo-PDCA), [E2-05a-Practicas-Mejora-Continua](E2-05a-Practicas-Mejora-Continua) y [08a-PMP](08a-PMP).

<!-- Revisado  ✅ -->

<!-- Revisión completa hasta 3d -->

<!-- Revisión  Correcta Juan José -->   