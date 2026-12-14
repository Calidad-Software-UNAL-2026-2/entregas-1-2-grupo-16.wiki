# Entrega 2 · Paso 3b — KPI de Proceso Crítico: Definición de Requisitos del Sistema/Software

> **Tipo de documento:** página de trabajo del equipo correspondiente al proceso crítico de Definición de Requisitos del Sistema/Software, elaborada a partir del molde [E2-03a-Molde-KPI-Proceso](E2-03a-Molde-KPI-Proceso) (que se conserva intacto) y enlazada en `_Sidebar.md`.

---

## 1. Identificación del proceso

- **Proceso:** Definición de Requisitos del Sistema/Software (*System/Software Requirements Definition* — ISO/IEC/IEEE 12207:2017, cláusula 6.4.3 / CMMI RD y REQM)
- **Caracterización en la Entrega 1:** [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos)
- **Por qué fue crítico:** De acuerdo con [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa), es el proceso con más requisitos de calidad asociados: interviene en los **16 RNF** (`#63` a `#78`) y concentra el **36,4 %** de las relaciones del análisis de Pareto (tabla 2.1 de [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa)). Es la causa raíz de dos riesgos relevantes: la ambigüedad entre los umbrales de 3 s y 2 s (`[RSG-14]`) y el crecimiento no controlado del alcance (`[RSG-11]`). Un error o una ambigüedad aquí se propaga al diseño, la verificación y la validación, y la aprobación de la línea base de requisitos (`[ACT-07]` `#85`, `[ACT-08]` `#86`, `[ACT-10]` `#88`) abre la ruta crítica del cronograma (ver [08a-PMP](08a-PMP), sección 5.2).
- **Alcance del control:** Este KPI mide **el proceso de especificación y control de cambios**, no el producto. El cumplimiento de latencia, disponibilidad, SUS o cualquier otra medida de producto se controla en el Paso 1 ([E2-01a-Seleccion-Caracteristicas](E2-01a-Seleccion-Caracteristicas)) y en el Paso 2 ([E2-02a-Calidad-En-Uso](E2-02a-Calidad-En-Uso)); aquí se mide si el equipo especifica, revisa, traza y controla los requisitos de forma consistente.

---

## 2. Objetivo GQM

*"Analizar el proceso de Definición de Requisitos del Sistema/Software con el propósito de controlarlo y mejorarlo con respecto a la calidad de la especificación, la trazabilidad bidireccional y el control de cambios de la línea base, desde el punto de vista del Líder de Ingeniería de Requisitos y del equipo de proyecto, en el contexto del desarrollo del sistema asistivo ScreenReader."*

> **Objetivo:** Analizar el proceso de Definición de Requisitos del Sistema/Software con el propósito de controlarlo y mejorarlo con respecto a la aprobación temprana de requisitos no ambiguos, la trazabilidad bidireccional completa y el análisis de impacto de los cambios posteriores a la línea base, desde el punto de vista del Líder de Ingeniería de Requisitos y del equipo de proyecto, en el contexto del desarrollo del sistema asistivo ScreenReader.

---

## 3. Preguntas

Las preguntas se derivan de lo que hizo crítico al proceso en la Entrega 1: los 16 RNF, la ambigüedad documentada en `[RSG-14]`, el riesgo de crecimiento de alcance `[RSG-11]` y la apertura de la ruta crítica.

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Qué proporción de requisitos (RF y RNF) se aprueba en la primera revisión sin ambigüedades, contradicciones ni criterios de aceptación no verificables? | Los 16 RNF (`#63` a `#78`), en particular los umbrales cuantitativos de `[RNF-01]` (`#63`) a `[RNF-04]` (`#66`); `[RSG-14]` (`#RSG-14`, ambigüedad 3 s vs. 2 s) y las actividades `[ACT-07]` (`#85`), `[ACT-08]` (`#86`) y `[ACT-10]` (`#88`) que abren la ruta crítica. |
| P2 | ¿Qué proporción de requisitos de la línea base conserva trazabilidad bidireccional completa desde las necesidades `N-01` a `N-06` hasta el módulo, el criterio de aceptación y la prueba planificada? | Los 16 RNF (`#63` a `#78`), `[RSG-11]` (`#RSG-11`, control del alcance), `[RSG-14]` (`#RSG-14`, seguimiento de ambigüedades) y `[ACT-08]` (`#86`, formulación de módulos `[MOD]`); práctica CMMI REQM SP 1.4. |
| P3 | ¿Qué proporción de solicitudes de cambio posteriores a la línea base se evalúa con análisis de impacto y aprobación formal antes de modificar el alcance? | `[RSG-11]` (`#RSG-11`, crecimiento de alcance) y `[RSG-14]` (`#RSG-14`, cambios derivados de requisitos ambiguos); línea base de 38 RF y 16 RNF documentada en [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos). |

---

## 4. KPI

> **Naturaleza de los valores.** Las metas y los umbrales de esta página son **valores objetivo propuestos para el control del proceso**, no resultados medidos. Esta entrega define qué se medirá, cómo, con qué fuente y con qué frecuencia; no reporta valores observados de estos KPI.

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral | Fuente y frecuencia |
|---|---|---|---|---|---|---|---|
| **KPI-1: Tasa de aprobación de requisitos en primera revisión sin ambigüedades** | P1 | **(Requisitos aprobados en la primera revisión sin observaciones bloqueantes / Total de requisitos revisados en el periodo) × 100**<br><br>**Definición operativa:** Se cuentan los issues `[RF-XX]` y `[RNF-XX]` revisados en cada sesión de revisión de requisitos. Un requisito se aprueba en primera revisión cuando el checklist no registra observaciones **bloqueantes**: ambigüedad, umbral contradictorio, criterio de aceptación no verificable, alcance incompleto o trazabilidad faltante. Las observaciones menores no bloqueantes no impiden la aprobación, pero quedan registradas. El dato se obtiene de los comentarios del checklist en GitHub Issues y de la etiqueta de línea base aprobada. | Porcentaje (0 %–100 %) | >= 90 % | < 75 % | La línea base tiene 38 RF y 16 RNF ([07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos)). La caracterización documenta que la ambigüedad 3 s vs. 2 s (`[RSG-14]`) solo se resolvió mediante revisión cruzada; un requisito que falla la primera revisión consume retrabajo y puede propagarse a diseño, verificación y validación. Se propone una meta de 90 % porque un margen pequeño de correcciones menores es razonable en un equipo académico; un valor menor al 75 % implica que al menos una cuarta parte de los requisitos revisados vuelve a especificación, comprometiendo la ruta crítica (`#85`, `#86`, `#88`). | GitHub Issues `[RF-XX]`/`[RNF-XX]` y comentarios del checklist de revisión. Se calcula en cada revisión de requisitos y al congelar cada línea base; consolidado mensual. |
| **KPI-2: Tasa de trazabilidad bidireccional completa de la línea base** | P2 | **(Requisitos con trazabilidad completa / Total de requisitos de la línea base) × 100**<br><br>**Definición operativa:** Por cada requisito de la línea base se verifica que existan y sean navegables cuatro enlaces: (1) necesidad de origen `N-01` a `N-06`; (2) módulo o issue padre `[MOD]` del sistema; (3) criterio de aceptación verificable; y (4) prueba o actividad de verificación/validación planificada. Un requisito con un enlace faltante o roto se cuenta como no trazable. El dato se obtiene de la matriz de trazabilidad en GitHub Issues/Projects y de los enlaces internos del issue. | Porcentaje (0 %–100 %) | 100 % | < 95 % | CMMI REQM SP 1.4 exige trazabilidad bidireccional; sin ella no se puede demostrar que los 16 RNF (`#63`–`#78`) llegan a pruebas ni evaluar el impacto de un cambio. La meta es 100 % porque un requisito huérfano es una falla de control de la línea base, no una variación tolerable. El umbral de alerta se fija en 95 % para detectar de inmediato una ruptura sistémica: con 54 requisitos (38 RF + 16 RNF), más de dos requisitos sin trazabilidad ya indica que la matriz se mantiene de forma parcial. | Matriz de trazabilidad en GitHub Issues/Projects y enlaces necesidad–módulo–criterio–prueba. Se verifica al aprobar la línea base y en cada cambio aprobado; auditoría mensual. |
| **KPI-3: Tasa de cambios de requisitos con análisis de impacto formal** | P3 | **(Solicitudes de cambio aprobadas con análisis de impacto documentado / Total de solicitudes de cambio aprobadas en el periodo) × 100**<br><br>**Definición operativa:** Se cuentan las solicitudes de cambio posteriores a la línea base que fueron aprobadas. Una solicitud cuenta como controlada si el issue registra: motivo del cambio, requisitos afectados, impacto en alcance, cronograma, presupuesto, riesgos y pruebas, y aprobación del responsable de requisitos y del líder de proyecto. Si no hay solicitudes en el periodo, el KPI se reporta como **N/A** y no como 100 %. El dato se obtiene del historial de issues de cambio y de la etiqueta de línea base. | Porcentaje (0 %–100 %) | 100 % | < 85 % | `[RSG-11]` (crecimiento de alcance) y `[RSG-14]` (cambios originados en ambigüedades) muestran que un cambio no controlado puede alterar la línea base, el presupuesto y la ruta crítica. La meta es 100 % porque todo cambio posterior a la línea base debe tener análisis de impacto; el umbral de 85 % permite detectar que más de una de cada siete solicitudes aprobadas se está colando sin control formal, situación que activa una revisión del proceso de cambios. | Issues de solicitud de cambio e historial de GitHub. Se calcula por solicitud y al cierre de cada hito; consolidado mensual. |

---

## 5. Trazabilidad, alcance y relación con el Paso 5

| KPI | Origen en la Entrega 1 | Evidencia documental |
|---|---|---|
| KPI-1 | 16 RNF (`#63`–`#78`), `[RSG-14]` y `[ACT-07]` (`#85`), `[ACT-08]` (`#86`), `[ACT-10]` (`#88`) | [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa) (tabla 1.1 y selección), [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos) (38 RF, 16 RNF y resolución de ambigüedad 3 s vs. 2 s) |
| KPI-2 | REQM SP 1.4, 16 RNF (`#63`–`#78`) y `[ACT-08]` (`#86`) | [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos) (trazabilidad desde `N-01` a `N-06` hasta módulos y pruebas) |
| KPI-3 | `[RSG-11]` y `[RSG-14]` | [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa) (riesgos), [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos) (control de cambios y línea base) |

- **Relación con el Paso 5:** La práctica **PC-01 (revisión por pares con checklist)** impacta **directamente** KPI-1 y KPI-2, porque es el mecanismo que detecta ambigüedades y verifica la trazabilidad antes de la línea base (ver [E2-05a-Practicas-Mejora-Continua](E2-05a-Practicas-Mejora-Continua), sección 2.1). KPI-3 no tiene hoy una práctica asociada con impacto directo: su control depende del procedimiento de cambios de [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos); la rutina semanal de riesgos (**PC-03**) solo lo apoya de forma indirecta al mantener visibles `[RSG-11]` (`#33`) y `[RSG-14]` (`#36`). **PC-04 (retrospectiva)** es la puerta de entrada al PDCA cuando cualquiera de los tres KPI se desvía.
- **Relación con el PDCA:** Si KPI-1, KPI-2 o KPI-3 cruzan su umbral, el equipo abre un ciclo PDCA como el de [E2-04a-Ciclo-PDCA](E2-04a-Ciclo-PDCA), analiza la causa raíz y estandariza la acción en la definición del proceso.
- **No duplicación:** Este KPI no mide el producto ni la calidad en uso. El cumplimiento de los umbrales de latencia, disponibilidad o usabilidad pertenece a los Pasos 1 y 2; aquí se mide el trabajo de especificación y control de requisitos.

---

## 6. Referencias

- **ISO/IEC/IEEE 12207:2017:** Definición de Requisitos del Sistema/Software (6.4.3).
- **CMMI-DEV v1.3:** RD (SG 2, SG 3; SP 2.1–2.3 y SP 3.3–3.4) y REQM (SG 1; SP 1.3–1.4), en el marco de **GG 2**.
- **Páginas internas:** [07a-Aplicacion-Normativa](07a-Aplicacion-Normativa), [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos), [E2-01a-Seleccion-Caracteristicas](E2-01a-Seleccion-Caracteristicas), [E2-03a-Molde-KPI-Proceso](E2-03a-Molde-KPI-Proceso), [E2-04a-Ciclo-PDCA](E2-04a-Ciclo-PDCA), [E2-05a-Practicas-Mejora-Continua](E2-05a-Practicas-Mejora-Continua) y [08a-PMP](08a-PMP).

<!-- Revisión: Pagina Correcta -->  