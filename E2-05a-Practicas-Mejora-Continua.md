# Entrega 2 · Paso 5a — Prácticas de mejora continua

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 5 se documenta en esta página.

---

## 0. Cómo se relacionan estas prácticas con el PDCA y con los KPI del Paso 3

El **PDCA** de [[E2-04a-Ciclo-PDCA]] es la mejora **formal**: se activa cuando un KPI del Paso 3 cruza su umbral de alerta, analiza la causa raíz, prueba una solución y estandariza el resultado. Las **prácticas de mejora continua** son hábitos técnicos y de gestión que se ejecutan de forma permanente, en pasos pequeños, y que hacen que esos ciclos formales sean más rápidos, baratos y efectivos. Dicho de otro modo: el PDCA corrige cuando el proceso se desvía; las prácticas evitan que la desviación crezca y preparan el terreno para que el ciclo PDCA encuentre datos, causas y responsables.

Las prácticas se seleccionaron con cinco criterios:

1. **Impacto verificable en al menos un KPI del Paso 3.** Las páginas de KPI desarrolladas son [[E2-03b-KPI-Definicion-Requisitos]], [[E2-03c-KPI-Validacion]] y [[E2-03d-KPI-Gestion-Riesgos]]. Cada práctica se traza al menos a un KPI, indicando si el impacto es **directo** o **indirecto/habilitador**; cuando también refuerza otro proceso (Verificación, Implementación/Integración, Evaluación y Control), ese efecto se declara como impacto indirecto y no se inventan KPI adicionales.
2. **Equilibrio entre naturaleza técnica y de gestión:** se seleccionan dos prácticas técnicas y dos de gestión.
3. **Encaje en el ciclo de vida iterativo** de [[04c-Modelo-Ciclo-Vida]]: cada práctica debe poder ejecutarse dentro de las tres iteraciones y no exigir una estructura organizacional inexistente.
4. **Bajo costo y alta frecuencia:** son hábitos que se integran a las ceremonias y herramientas que el equipo ya usa (GitHub Issues, Projects, Actions y la Wiki), no reuniones adicionales de varias horas.
5. **Referencia en CMMI y en lo visto en clase:** revisión por pares, integración continua, gestión visual, retrospectivas, Kaizen y análisis de causa raíz, todas adaptadas al nivel de madurez **CMMI Nivel 2 (GG 2)** que el equipo declaró en la Entrega 1.

---

## 1. Resumen de las prácticas seleccionadas

| ID | Práctica | Naturaleza | Frecuencia (propuesta salvo nota) | Proceso del mapa que refuerza ([[03a-Mapa-Procesos-Caracterizacion]]) | KPI del Paso 3 que impacta | Tipo de impacto |
|---|---|---|---|---|---|---|
| **PC-01** | Revisión por pares con checklist de requisitos y código | **Técnica** | Cada requisito antes de la línea base y cada Pull Request | Definición de Requisitos del Sistema/Software; Verificación; Aseguramiento de la Calidad; Gestión de la Configuración | **KPI-1 y KPI-2** de [[E2-03b-KPI-Definicion-Requisitos]] (aprobación en primera revisión y trazabilidad); **KPI-3** de [[E2-03d-KPI-Gestion-Riesgos]] (cobertura anticipada de riesgos) | **Directo** sobre Requisitos / **Indirecto** sobre Riesgos (el checklist detecta ambigüedades y facilita registrarlas como riesgo/disparador controlado) |
| **PC-02** | Integración continua con regresión automatizada y presupuesto de rendimiento | **Técnica** | Cada push/Pull Request y ejecución nocturna (propuesta) | Implementación; Integración; Verificación; Medición; Gestión de la Configuración | **KPI-1** y **KPI-3** de [[E2-03d-KPI-Gestion-Riesgos]] | **Indirecto / habilitador** (aporta evidencia para cerrar mitigaciones y detectar regresiones antes de la validación) |
| **PC-03** | Rutina semanal de gestión visual de riesgos y mitigaciones | **Gestión** | Semanal (10 min) y auditoría formal por hito (respaldado por [[E2-04a-Ciclo-PDCA]]) | Gestión de Riesgos; Evaluación y Control del Proyecto; Planificación del Proyecto; Medición | **KPI-1, KPI-2 y KPI-3** de [[E2-03d-KPI-Gestion-Riesgos]]; **KPI-2** de [[E2-03c-KPI-Validacion]] (vía `[RSG-07]`) | **Directo** sobre Riesgos / **Indirecto-habilitador** sobre Validación (la rutina anticipa la disponibilidad de usuarios, pero no ejecuta las sesiones) |
| **PC-04** | Retrospectiva quincenal Kaizen con acciones SMART y lecciones aprendidas | **Gestión** | Quincenal (45 min, propuesta) y meta-retrospectiva mensual (propuesta) | Evaluación y Control del Proyecto; Gestión de la Calidad; Medición; Gestión de Riesgos | **KPI-1** y **KPI-2** de [[E2-03d-KPI-Gestion-Riesgos]]; **KPI-3** de [[E2-03c-KPI-Validacion]] | **Indirecto** (genera acciones correctivas y seguimiento, pero no sustituye la medición formal del KPI ni la re-verificación de anomalías) |

> **Trazabilidad de los KPI (alcance real).** Las páginas de KPI del Paso 3 desarrolladas en la Wiki son [[E2-03b-KPI-Definicion-Requisitos]] (KPI-1 a KPI-3), [[E2-03c-KPI-Validacion]] (KPI-1 a KPI-3) y [[E2-03d-KPI-Gestion-Riesgos]] (KPI-1 a KPI-3). `E2-03a-Molde-KPI-Proceso` es solo un molde y **no define KPI**. Cuando una práctica refuerza un proceso que no tiene KPI desarrollado (Verificación, Implementación/Integración, Evaluación y Control), el efecto se declara como **impacto indirecto sobre el proceso**; no se inventan KPI adicionales ni se atribuyen relaciones que la práctica no pueda sostener.

---

## 2. Caracterización de cada práctica

### 2.1 PC-01 — Revisión por pares con checklist de requisitos y código

- **Naturaleza:** Técnica.
- **Referentes:** CMMI **VER SP 2.1, SP 2.2 y SP 2.3** (preparar, conducir y analizar revisiones por pares), **RD SP 3.3 y SP 3.4** (analizar la suficiencia y el equilibrio de los requisitos) y **REQM SP 1.4** (mantener la trazabilidad bidireccional); ISO/IEC/IEEE 12207:2017, procesos de **Definición de Requisitos (6.4.3)** y **Verificación (6.4.9)**; revisión por pares e inspección ligera vistas en clase.
- **Por qué se selecciona:** En ScreenReader, un requisito ambiguo o un error de código no se detecta por inspección visual del usuario: si el OCR omite un párrafo, si el orden de lectura se altera o si la línea Braille se desincroniza, la persona con discapacidad visual no tiene un canal alterno para notarlo. La revisión por pares es una forma de bajo costo de detectar esos defectos antes de que lleguen a la línea base, al código integrado o a la validación con usuarios reales. Además, atiende causas de riesgo ya identificadas en la Entrega 1, como `[RSG-14]` (ambigüedad 3 s vs. 2 s) y el retrabajo que compite con las acciones de mitigación.

**Cómo se aplica en el proyecto:**

1. **Dos modalidades con el mismo espíritu:** (a) revisión de requisitos antes de congelar la línea base y (b) revisión de código en cada Pull Request. Ninguna persona revisa su propio artefacto.
2. **Checklist de requisitos.** Antes de aprobar un issue `[RF-XX]` o `[RNF-XX]`, el revisor verifica: atomicidad; criterio de aceptación medible; trazabilidad a `N-01` a `N-06` y al módulo; cobertura de los escenarios accesibles (sin visión, con línea Braille, con voz y sin voz); tratamiento de fallos (PDF escaneado, archivo corrupto, API caída, desconexión Braille); ausencia de contradicciones como 3 s vs. 2 s; y cumplimiento de WCAG 2.1 AA cuando aplique. El checklist se copia como comentario en el issue y se marca casilla por casilla.
3. **Checklist de código.** En cada Pull Request se revisa: prueba unitaria que cubre el cambio; manejo de errores sin cierre inesperado (`RNF-09`); que la operación no bloquee el hilo de interfaz; que los logs no expongan documentos ni datos personales (`RNF-13`); compatibilidad multiplataforma (`RNF-11`); prueba de integración con TTS, OCR o Braille cuando el cambio toca esas fronteras; y actualización de la trazabilidad o documentación afectada.
4. **Flujo y límites (propuesta operativa).** El autor hace una autoevaluación y abre el Pull Request; asigna un revisor distinto, siguiendo una rotación semanal; el revisor responde en un máximo de **24 horas hábiles (propuesta)**; los comentarios se clasifican como **bloqueante, mayor o menor**; el autor corrige y el revisor aprueba. No se hace merge sin al menos una aprobación y el pipeline en verde. Para que la revisión sea efectiva, se propone limitar cada Pull Request a **~400 líneas o un módulo** y cada sesión de requisitos a **~10 issues o 45 minutos**.
5. **Evidencia y mejora de la propia práctica.** Los comentarios quedan en GitHub; cada línea base conserva el checklist firmado. Cada semana se revisan dos indicadores de adopción: porcentaje de Pull Requests con revisor distinto al autor y tiempo medio de revisión. Si el tiempo de revisión supera **48 horas hábiles (propuesta)** o el porcentaje de revisión cae por debajo de **90 % (meta propuesta)**, se ajusta la rotación o se reduce el tamaño de los lotes.

- **Proceso del mapa que refuerza:** **Definición de Requisitos del Sistema/Software** ([[07d‐Proceso‐Definicion‐Requisitos]]), **Verificación** y **Aseguramiento de la Calidad**, caracterizados en [[03a-Mapa-Procesos-Caracterizacion]] (secciones 3.2 y 3.3). También refuerza **Gestión de la Configuración**, porque la aprobación de la revisión es la evidencia que autoriza el cambio.
- **KPI que impacta:**
  - **Impacto directo sobre KPI-1 de [[E2-03b-KPI-Definicion-Requisitos]] — Tasa de aprobación de requisitos en primera revisión sin ambigüedades (meta >= 90 %, umbral de alerta < 75 %).** El checklist es el mecanismo que detecta ambigüedades, umbrales contradictorios y criterios de aceptación no verificables antes de la línea base; sin esa revisión, esos defectos llegan a la primera revisión y reducen el indicador.
  - **Impacto directo sobre KPI-2 de [[E2-03b-KPI-Definicion-Requisitos]] — Tasa de trazabilidad bidireccional completa (meta 100 %, umbral de alerta < 95 %).** El checklist verifica, antes de aprobar cada issue `[RF-XX]`/`[RNF-XX]`, los enlaces a la necesidad de origen (`N-01` a `N-06`), al módulo, al criterio de aceptación y a la prueba planificada.
  - **Impacto indirecto sobre KPI-3 de [[E2-03d-KPI-Gestion-Riesgos]] — Tasa de cobertura anticipada de riesgos materializados (meta >= 85 %, umbral de alerta < 70 %).** Los hallazgos de la revisión (ambigüedades, requisitos faltantes, criterios no verificables) pueden registrarse como riesgos o disparadores antes de convertirse en defectos de desarrollo o validación. Así, cuando un problema ocurre, aumenta la probabilidad de que ya estuviera identificado en la línea base de riesgos, que es lo que mide el numerador del KPI.
- **Impacto indirecto sobre procesos reforzados sin KPI de proceso publicado:** Verificación y Aseguramiento de la Calidad.
- **Indicadores de adopción (propuestos):** >= 90 % de Pull Requests con revisor distinto al autor; >= 80 % de requisitos con checklist diligenciado; tiempo medio de revisión <= 24 horas hábiles; reducción del retrabajo por requisito entre Iteración 1 e Iteración 3 (comparación interna del equipo).
- **Conexión con el PDCA:** aporta evidencia útil para la fase **Check** (defectos encontrados antes de la línea base) y puede alimentar la fase **Plan** de un PDCA si los hallazgos revelan una causa sistémica; además, los hallazgos pueden registrarse como riesgos/disparadores en la rutina de [[E2-04a-Ciclo-PDCA]]/PC-03.

---

### 2.2 PC-02 — Integración continua con regresión automatizada y presupuesto de rendimiento

- **Naturaleza:** Técnica.
- **Referentes:** CMMI **VER SG 1 y SG 3** (preparar la verificación y verificar los productos seleccionados), **CM** (control de configuración y líneas base) y **PMC** (monitoreo del proyecto); ISO/IEC/IEEE 12207:2017, procesos de **Implementación (6.4.7)**, **Integración (6.4.8)**, **Verificación (6.4.9)** y **Medición (6.3.7)**; integración continua y automatización de pruebas vistas en clase.
- **Por qué se selecciona:** ScreenReader depende de una cadena heterogénea —extracción de PDF/Word/HTML, OCR, TTS, contextualización por IA y traducción Braille vía `louis`/`BRLTTY`— en la que un cambio pequeño puede romper una frontera lejana. Además, los umbrales de calidad son cuantitativos y no negociables: inicio de lectura y Braille <= 2 s en el 99,5 % de los casos, contextualización IA < 3 s y disponibilidad del 99,5 %. Sin una verificación automática y repetible, esos umbrales se comprueban tarde y de forma manual, cuando corregir es más costoso. La práctica es una mitigación directa de `[RSG-01]` (fallo de OCR), `[RSG-03]` (latencia), `[RSG-05]` (incompatibilidad multiplataforma) y `[RSG-16]` (actualizaciones que interrumpen el servicio).

**Cómo se aplica en el proyecto:**

1. **Pipeline único en GitHub Actions (propuesta técnica).** Se dispara en cada push y Pull Request a la rama principal, y en una ejecución nocturna completa. Etapas sugeridas: análisis estático y formato (`ruff`), tipado (`mypy`), pruebas unitarias (`pytest`), cobertura (`pytest-cov`), pruebas de integración con dobles de OCR/TTS/IA y un simulador de `BRLTTY`, pruebas de contrato de APIs externas y pruebas de rendimiento.
2. **Pirámide de pruebas adaptada al dominio (propuesta).** Aproximadamente 70 % unitarias, 20 % de integración y 10 % de extremo a extremo. Las pruebas de extremo a extremo cubren flujos críticos: cargar un PDF escaneado, escuchar la contextualización, navegar por voz, conectar una línea Braille, avanzar párrafos con los botones físicos y desconectar el periférico sin perder la posición.
3. **Presupuesto de rendimiento ejecutable (umbrales respaldados por la línea base de requisitos).** El pipeline mide y falla si el percentil 95 supera los umbrales del proyecto: primera página y sincronización Braille <= 2 s; contextualización IA < 3 s; navegación <= 250 ms (`RNF-04`). La ejecución nocturna de carga y estrés (herramienta propuesta: Locust) verifica la disponibilidad objetivo del 99,5 %. Los resultados se guardan como resumen del job y se comparan contra la línea base de la iteración anterior.
4. **Regla de regresión:** todo defecto corregido agrega una prueba que lo reproduce; ningún cambio de comportamiento se acepta sin prueba. La cobertura mínima se fija en **>= 80 %** (propuesta de calidad interna, alineada con `RNF-15`) y se revisa por iteración.
5. **Manejo de pruebas inestables (propuesta).** Una prueba intermitente se marca con la etiqueta `test:inestable`, se le asigna responsable y se corrige o se elimina en un máximo de **5 días hábiles**. No se permite desactivar una prueba sin justificación registrada. La rama principal queda protegida: no se acepta push directo, se exige un revisor y el pipeline en verde.
6. **Braille y hardware.** Las pruebas automáticas usan un simulador para la lógica de traducción y sincronización; una vez por iteración se ejecuta una prueba manual guiada con una línea Braille física (USB y Bluetooth) y se registra la evidencia en el issue de la actividad correspondiente. Así se cubre lo automatizable sin asumir que el hardware real se valida solo con CI.

- **Proceso del mapa que refuerza:** **Implementación**, **Integración**, **Verificación** y **Medición**, caracterizados en [[03a-Mapa-Procesos-Caracterizacion]] (secciones 3.2 y 3.3). También refuerza **Gestión de la Configuración** al mantener la rama principal y las líneas base siempre verificadas.
- **KPI que impacta:**
  - **Impacto indirecto / habilitador sobre KPI-1 de [[E2-03d-KPI-Gestion-Riesgos]] — Tasa de cumplimiento oportuno de acciones de mitigación de riesgos críticos y altos (meta >= 90 %, umbral de alerta < 75 %).** Las pruebas automatizadas pueden servir como evidencia de cierre para mitigaciones técnicas asociadas a `[RSG-01]`, `[RSG-03]`, `[RSG-05]` y `[RSG-16]`; ayudan a demostrar que la acción se ejecutó, pero no sustituyen la gestión del plazo.
  - **Impacto indirecto sobre KPI-3 de [[E2-03d-KPI-Gestion-Riesgos]] — Tasa de cobertura anticipada de riesgos materializados (meta >= 85 %, umbral de alerta < 70 %).** Las regresiones e incumplimientos de rendimiento detectados en CI se convierten en hallazgos controlados antes de la validación con usuarios, reduciendo la probabilidad de eventos no previstos.
- **Impacto indirecto sobre procesos reforzados sin KPI de proceso publicado:** Verificación, Integración, Implementación y Medición. La práctica también reduce los defectos que llegan a Validación, pero no se le atribuye un KPI de ese proceso.
- **Indicadores de adopción (propuestos):** >= 90 % de Pull Requests con pipeline en verde antes del merge; cobertura >= 80 %; percentil 95 de latencia dentro de los umbrales en cada iteración; <= 1 defecto escapado por iteración; tiempo medio de detección de una regresión < 1 día.
- **Conexión con el PDCA:** es la fuente principal de datos de la fase **Check** para los KPI de rendimiento y calidad. Cuando un umbral se incumple de forma sostenida, el equipo abre un PDCA con evidencia objetiva (gráficas, logs y pruebas fallidas), en lugar de discutir percepciones.

---

### 2.3 PC-03 — Rutina semanal de gestión visual de riesgos y mitigaciones

- **Naturaleza:** Gestión.
- **Referentes:** CMMI **RSKM SP 3.2** (monitorear periódicamente el estado de cada riesgo e implementar el plan de mitigación) y **PMC SP 1.3** (monitorear los riesgos del proyecto); ISO/IEC/IEEE 12207:2017, **Gestión de Riesgos (6.3.4 e)**; gestión visual, tablero Kanban y reuniones de seguimiento vistas en clase. Es la práctica que **estandariza el cambio exitoso del PDCA** documentado en [[E2-04a-Ciclo-PDCA]].
- **Por qué se selecciona:** El PDCA de la Entrega 2 encontró que el 60 % de las acciones de mitigación llegaron vencidas porque los riesgos vivían en una vista separada del trabajo diario y solo se auditaban al cierre de la iteración. Esta práctica convierte la revisión de riesgos en un hábito semanal, visible en el mismo tablero que las tareas de desarrollo, y ataca la causa raíz identificada: la desconexión entre el Registro de Riesgos y la ejecución semanal. Es la práctica de gestión con mayor impacto directo sobre los tres KPI de Gestión de Riesgos.

**Cómo se aplica en el proyecto:**

1. **Bloque fijo de 10 minutos al inicio de la reunión semanal.** El facilitador (líder de Gestión de Riesgos) abre la vista *Registro de Riesgos* de GitHub Projects, ordenada por severidad y fecha de vencimiento. No se revisan todos los riesgos: se revisan los críticos y altos activos, las mitigaciones que vencen en los próximos 7 días y los riesgos cuyo disparador cambió.
2. **Cada responsable actualiza su issue antes de la reunión** con cuatro datos: estado (en curso, bloqueado, vencido), estado del disparador (verde, ámbar, rojo), próxima acción con fecha y apoyo que necesita. La actualización queda como comentario trazable en el issue `[RSG-XX]`; no se acepta un reporte verbal sin registro.
3. **Señales visuales y límite de trabajo en curso.** Se usan etiquetas de tablero como `riesgo: vence-pronto` (creada en el PDCA) y, de forma propuesta, `riesgo: bloqueado` y `riesgo: disparado`. Cada persona puede tener como máximo **dos acciones de mitigación en progreso (propuesta WIP)**; si se supera el límite, el equipo se concentra en cerrar o desbloquear antes de iniciar una nueva. Las mitigaciones próximas a vencer se reflejan como tarjetas vinculadas en el tablero activo de la iteración, junto a las tareas de código (acción estandarizada por el PDCA).
4. **Disparadores observables y activación de contingencias.** La rutina verifica los disparadores ya registrados en los issues `[RSG-XX]` y en la caracterización [[07e-Proceso-Gestion-Riesgos]]. Como guía operativa (propuesta), pueden usarse señales observables como: precisión de OCR por debajo del objetivo de la muestra o páginas con texto faltante (`[RSG-01]`); percentil 95 de inicio de lectura/Braille por encima de 2 s o contextualización IA por encima de 3 s en mediciones consecutivas (`[RSG-03]`); falta de confirmación de usuarios/instituciones aliadas con suficiente antelación a la validación (`[RSG-07]`); errores o latencia anormal de APIs externas (`[RSG-09]`); desviación de esfuerzo relevante en una iteración (`[RSG-12]`); y requisito con umbrales contradictorios sin resolver (`[RSG-14]`). Los umbrales numéricos concretos de estas señales deben definirse/confirmarse en la planeación o en los issues de riesgo; los tiempos de **2 s y 3 s sí están respaldados** por la línea base de requisitos. Si un disparador se activa, el plan de contingencia se ejecuta o se escala y la decisión queda registrada (plazo de escalamiento: **24 horas, propuesta**).
5. **Barrido mensual de riesgos nuevos.** Al cierre de cada iteración se dedican 15 minutos a revisar incidentes, comentarios de revisión, fallos del pipeline, feedback de usuarios y cambios de alcance para identificar riesgos emergentes. Todo riesgo nuevo se registra como issue `[RSG-XX]`, se evalúa con probabilidad × impacto y se incorpora al perfil.
6. **Auditoría formal por hito.** Además de la rutina semanal, al cierre de cada hito se recalcula el estado de los tres KPI de riesgos y se deja evidencia en la Wiki. Esto mantiene la separación entre el hábito semanal (operativo) y la auditoría formal (hito), tal como quedó definido en [[07e-Proceso-Gestion-Riesgos]].

- **Proceso del mapa que refuerza:** **Gestión de Riesgos** ([[07e-Proceso-Gestion-Riesgos]]), **Evaluación y Control del Proyecto** y **Planificación del Proyecto**, caracterizados en [[03a-Mapa-Procesos-Caracterizacion]] (sección 3.1). También refuerza **Medición**, porque produce los datos que alimentan los KPI.
- **KPI que impacta:**
  - **KPI-1 de [[E2-03d-KPI-Gestion-Riesgos]] — Tasa de cumplimiento oportuno de acciones de mitigación de riesgos críticos y altos (meta >= 90 %, umbral de alerta < 75 %).** La revisión semanal, el límite de trabajo en curso y el desglose de acciones externas evitan que las mitigaciones lleguen vencidas al cierre de la iteración. Es el KPI que disparó el PDCA y el que esta práctica debe sostener en el tiempo.
  - **KPI-2 de [[E2-03d-KPI-Gestion-Riesgos]] — Cumplimiento de auditorías periódicas de disparadores de riesgo (meta 100 %, umbral de alerta < 85 %).** La rutina semanal convierte la auditoría de disparadores en una cita fija y registrable, en lugar de una actividad que se recuerda solo al cierre del hito.
  - **KPI-3 de [[E2-03d-KPI-Gestion-Riesgos]] — Tasa de cobertura anticipada de riesgos materializados (meta >= 85 %, umbral de alerta < 70 %).** El barrido mensual de riesgos nuevos y la revisión de incidentes aumentan la proporción de problemas que ya estaban identificados antes de afectar la ruta crítica o la reserva de contingencia.
  - **Impacto indirecto / habilitador sobre KPI-2 de [[E2-03c-KPI-Validacion]] — Tasa de cumplimiento del plan de sesiones y participantes de validación (meta >= 90 %, umbral de alerta < 75 %).** La rutina mantiene visible `[RSG-07]` y permite anticipar la confirmación de usuarios e instituciones, pero la ejecución de las sesiones pertenece al proceso de Validación.
- **Indicadores de adopción (propuestos, alineados con KPI-2/KPI-1):** 100 % de reuniones semanales con el bloque de riesgos; >= 90 % de riesgos críticos y altos actualizados cada semana; 100 % de disparadores revisados en la fecha programada; y número de riesgos nuevos identificados por iteración (se espera que no sea cero de forma sostenida: un valor cero puede indicar que el barrido no se está haciendo).
- **Conexión con el PDCA:** es la fase **Act** del PDCA de riesgos convertida en hábito, y a la vez alimenta el **Check** de los ciclos siguientes con datos semanales. Si un KPI vuelve a cruzar el umbral, el equipo ya tiene la línea base, las causas y los responsables para abrir un nuevo ciclo.

---

### 2.4 PC-04 — Retrospectiva quincenal Kaizen con acciones SMART y lecciones aprendidas

- **Naturaleza:** Gestión.
- **Referentes:** CMMI **PMC** (monitoreo y control del proyecto, acciones correctivas hasta el cierre), **CAR** (análisis y resolución de causas) y **OPF** (mejora de procesos organizacionales, adaptada al alcance académico); ISO/IEC/IEEE 12207:2017, **Evaluación y Control del Proyecto (6.3.2)** y **Aseguramiento de la Calidad (6.3.8)**; retrospectivas, Kaizen y lecciones aprendidas vistas en clase.
- **Por qué se selecciona:** Las otras tres prácticas generan datos y detectan problemas, pero sin un espacio explícito para reflexionar y comprometer mejoras, el equipo corre el riesgo de repetir los mismos errores iteración tras iteración. La retrospectiva es la práctica de gestión que convierte los datos de los KPI, del pipeline y de las revisiones en **acciones pequeñas, con dueño y fecha**, y que cierra el ciclo de aprendizaje. También evita que el PDCA sea la única instancia de mejora: las mejoras que no requieren un análisis formal se resuelven aquí, en pasos pequeños.

**Cómo se aplica en el proyecto:**

1. **Cadencia quincenal, al cierre de cada iteración o sprint.** Duración máxima: **45 minutos**. El facilitador es rotativo y no es el líder del proyecto, para que la conversación no se convierta en un informe de avance. Un integrante actúa como secretario y registra las decisiones.
2. **Primero los datos, después las opiniones.** La retrospectiva empieza con un tablero de 5 minutos: KPI de riesgos y de validación, resultado del pipeline, cobertura, revisiones pendientes, defectos escapados y estado de las acciones de la retrospectiva anterior. Sin datos, las conclusiones son impresiones.
3. **Formato Start / Stop / Continue + análisis de causa.** El equipo identifica qué debe empezar a hacer, qué debe dejar de hacer y qué debe seguir haciendo. Para el problema más repetido se aplican los **5 porqués**; si la causa es sistémica y afecta un KPI, se abre un PDCA formal en [[E2-04a-Ciclo-PDCA]] en lugar de crear una tarea suelta.
4. **Máximo tres acciones por retrospectiva.** Cada acción se formula como **SMART** (específica, medible, alcanzable, relevante y con fecha), tiene un responsable, una fecha de cierre y un indicador de éxito. Se registra como issue en GitHub Projects con la etiqueta `mejora-continua` y se vincula al proceso o al KPI que pretende mejorar. Limitar a tres evita el cementerio de acciones que nadie cierra.
5. **Revisión de acciones anteriores como primer punto.** Antes de proponer nuevas acciones, se revisa el estado de las anteriores: cerrada, en curso o no iniciada. Si no se cumplió, se analiza la causa y se renegocia el plazo o se cierra con justificación; no se acumula deuda de mejora.
6. **Gestión del conocimiento.** Las lecciones aprendidas se registran en la Wiki y, cuando aplican, se incorporan a los checklists de PC-01, al pipeline de PC-02, a la rutina de PC-03 o a la definición del proceso en [[07d‐Proceso‐Definicion‐Requisitos]] o [[07e-Proceso-Gestion-Riesgos]]. Una lección que no cambia un artefacto o un hábito es solo un acta.
7. **Meta-retrospectiva mensual.** Una vez al mes, el equipo evalúa si la retrospectiva misma está funcionando: ¿se están cerrando las acciones?, ¿se repiten los mismos problemas?, ¿el formato es útil? Si no, se ajusta la práctica. Esto aplica el principio Kaizen a la propia mejora continua.

- **Proceso del mapa que refuerza:** **Evaluación y Control del Proyecto**, **Gestión de la Calidad**, **Medición** y **Aseguramiento de la Calidad**, caracterizados en [[03a-Mapa-Procesos-Caracterizacion]] (secciones 3.1 y 3.2). También refuerza la **Gestión de Riesgos**, porque las lecciones aprendidas alimentan el barrido de riesgos nuevos de PC-03.
- **KPI que impacta:**
  - **Impacto indirecto sobre KPI-1 de [[E2-03d-KPI-Gestion-Riesgos]] — Tasa de cumplimiento oportuno de acciones de mitigación de riesgos críticos y altos (meta >= 90 %, umbral de alerta < 75 %).** La retrospectiva identifica bloqueos sistémicos que impiden cerrar mitigaciones (por ejemplo, dependencia de terceros, falta de tiempo o tareas mal dimensionadas) y compromete acciones para eliminarlos.
  - **Impacto indirecto sobre KPI-2 de [[E2-03d-KPI-Gestion-Riesgos]] — Cumplimiento de auditorías periódicas de disparadores de riesgo (meta 100 %, umbral de alerta < 85 %).** La retrospectiva revisa si la rutina semanal de riesgos se cumplió y, cuando no, genera una acción correctiva con responsable y fecha.
  - **Impacto indirecto sobre KPI-3 de [[E2-03c-KPI-Validacion]] — Tasa de cierre verificado de anomalías críticas y mayores de validación (meta 100 %, umbral de alerta < 85 %).** La retrospectiva convierte los hallazgos de validación en acciones con dueño y fecha, pero no sustituye la corrección ni la re-verificación que exige el KPI.
- **Impacto indirecto sobre procesos reforzados sin KPI de proceso publicado:** Evaluación y Control del Proyecto y Gestión de la Calidad.
- **Indicadores de adopción (propuestos):** >= 90 % de retrospectivas realizadas en la fecha; <= 3 acciones abiertas por retrospectiva; >= 80 % de acciones cerradas en la fecha comprometida; reducción de la reincidencia de problemas entre iteraciones (comparación interna).
- **Conexión con el PDCA:** es la puerta de entrada al PDCA formal. Cuando una acción de mejora no basta o el problema afecta un KPI de forma sostenida, la retrospectiva documenta la evidencia y abre un ciclo PDCA; cuando la acción es pequeña y local, se resuelve sin ceremonial. Así se evita tanto la mejora informal sin seguimiento como el PDCA sobredimensionado para problemas menores.

---

## 3. Indicadores de adopción de las prácticas

Una práctica no se considera adoptada porque esté escrita en la Wiki, sino porque deja evidencia periódica. Estos son los indicadores que el equipo revisará en la retrospectiva quincenal y en la auditoría de cada hito:

| Práctica | Indicador de adopción | Meta | Fuente del dato | Frecuencia |
|---|---|---|---|---|
| PC-01 | Pull Requests con revisor distinto al autor | >= 90 % | Historial de Pull Requests de GitHub | Semanal |
| PC-01 | Requisitos con checklist de revisión diligenciado antes de la línea base | >= 80 % | Comentarios en issues `[RF-XX]` y `[RNF-XX]` | Por línea base |
| PC-02 | Pull Requests con pipeline en verde antes del merge | >= 90 % | GitHub Actions | Semanal |
| PC-02 | Cobertura de pruebas y percentil 95 de latencia | >= 80 % y dentro de 2 s / 3 s | Reporte de `pytest-cov` y benchmark | Por iteración |
| PC-02 | Defectos escapados a validación | <= 1 por iteración | Issues de defectos y acta de validación | Por iteración |
| PC-03 | Riesgos críticos y altos actualizados en la reunión semanal | >= 90 % | Vista *Registro de Riesgos* de GitHub Projects | Semanal |
| PC-03 | Acciones de mitigación cerradas a tiempo | >= 90 % | Issues `[RSG-XX]` y vista *Registro de Riesgos* | Semanal |
| PC-03 | Disparadores revisados en la fecha programada | 100 % | Comentarios trazables en los issues de riesgo | Semanal |
| PC-04 | Retrospectivas realizadas | >= 90 % | Actas en la Wiki | Quincenal |
| PC-04 | Acciones de mejora cerradas en la fecha comprometida | >= 80 % | GitHub Projects, etiqueta `mejora-continua` | Quincenal |

---

## 4. Plan de implantación dentro del ciclo de vida iterativo

Las prácticas no se implantan todas el primer día ni se dejan para el final: se introducen de forma incremental, coherente con las tres iteraciones de [[04c-Modelo-Ciclo-Vida]].

| Momento | Qué se implanta | Evidencia esperada |
|---|---|---|
| **Semana 1 (preparación)** | Checklist de PC-01, esqueleto del pipeline de PC-02, etiquetas y vista de riesgos de PC-03, plantilla de retrospectiva de PC-04. Asignación de responsables y línea base de los indicadores de adopción. | Plantillas en la Wiki, workflow inicial en GitHub Actions y etiquetas creadas. |
| **Iteración 1 — Núcleo de lectura vocal** | PC-01 y PC-02 activas desde el primer Pull Request; PC-03 se ejecuta semanalmente; PC-04 al cierre de la iteración. | Primeros Pull Requests revisados, pipeline con pruebas unitarias y de integración, acta de la primera retrospectiva. |
| **Iteración 2 — Braille y navegación** | Se amplía PC-02 con pruebas de sincronización Braille y presupuesto de rendimiento; PC-03 incorpora los disparadores de `[RSG-03]` y `[RSG-07]`; PC-04 revisa las acciones de la iteración anterior. | Evidencia de pruebas Braille, revisión de disparadores y acciones de mejora cerradas. |
| **Iteración 3 — IA y actualizaciones** | Las cuatro prácticas operan a plena capacidad; se revisan los indicadores de adopción y se ajustan las que no estén funcionando. | Tablero de indicadores, auditoría de riesgos y retrospectiva con lecciones aprendidas. |
| **Cierre y actualización del PMP** | Se estandarizan las prácticas en la definición de los procesos ([[07d‐Proceso‐Definicion‐Requisitos]], [[07e-Proceso-Gestion-Riesgos]]) y en el PMP ([[08a-PMP]]). | Historial de revisiones del PMP y páginas de proceso actualizadas. |

---

## 5. Riesgos de la implantación y cómo se mitigan

| Riesgo de la práctica | Efecto si no se mitiga | Mitigación |
|---|---|---|
| **Falta de tiempo del equipo** | Las prácticas se perciben como trabajo extra y se abandonan en las semanas de mayor carga. | Se integran a ceremonias y herramientas existentes; PC-03 dura 10 minutos y PC-04 máximo 45; se limita a tres acciones por retrospectiva. |
| **Revisiones superficiales** | PC-01 se convierte en una firma de aprobación y no detecta defectos. | Checklist obligatorio, rotación de revisores, límite de tamaño por Pull Request (propuesta) y auditoría muestral del líder de calidad. |
| **Pipeline lento o inestable** | El equipo evita ejecutar PC-02 o ignora sus fallos. | Etapas rápidas en cada Pull Request y suite completa nocturna (propuesta); pruebas inestables con dueño y plazo de 5 días hábiles (propuesta); rama principal protegida. |
| **Retrospectivas sin seguimiento** | PC-04 genera actas que nadie lee y acciones que nunca se cierran. | Máximo tres acciones SMART, revisión de acciones anteriores como primer punto y tablero visible en GitHub Projects. |
| **Rutina de riesgos burocrática** | PC-03 se convierte en una lectura mecánica del tablero. | Revisión solo de riesgos críticos, altos y próximos a vencer; actualización previa en el issue; disparadores observables y decisiones registradas. |
| **Resistencia al cambio** | Las prácticas se adoptan solo en apariencia. | Piloto en la Iteración 1, medición de indicadores de adopción, ajuste en la retrospectiva y reconocimiento de las mejoras visibles. |

---

## 6. Conexión explícita con el PDCA y con el PMP

| Práctica | Fase del PDCA que fortalece | Qué aporta |
|---|---|---|
| PC-01 | **Plan / Check** | Detecta ambigüedades y defectos antes de la línea base y antes del merge; genera evidencia para el análisis de causas. |
| PC-02 | **Check** | Mide de forma objetiva latencia, regresiones, cobertura y disponibilidad; produce los datos que disparan un PDCA. |
| PC-03 | **Act** | Convierte la revisión semanal de riesgos y el seguimiento de mitigaciones en un hábito permanente, tal como se estandarizó en [[E2-04a-Ciclo-PDCA]]. |
| PC-04 | **Act / Plan** | Cierra el ciclo de aprendizaje, convierte lecciones en acciones y decide cuándo un problema menor requiere un PDCA formal. |

Estas prácticas deben quedar reflejadas en la actualización del PMP ([[08a-PMP]]) en las secciones de **Gestión de la Calidad**, **Gestión de Riesgos** y **Seguimiento y Control**, y en la definición de los procesos de [[07d‐Proceso‐Definicion‐Requisitos]] y [[07e-Proceso-Gestion-Riesgos]]. No se crean procesos nuevos: se refuerzan los procesos críticos que ya existen en el mapa de procesos.

---

## 7. Autoevaluación del entregable

| Requisito del Paso 5 | Cumplimiento |
|---|---|
| Mínimo tres prácticas | **Cuatro** prácticas caracterizadas (PC-01 a PC-04). |
| Al menos una práctica técnica | **Dos:** PC-01 y PC-02. |
| Al menos una práctica de gestión | **Dos:** PC-03 y PC-04. |
| Cada práctica impacta al menos un KPI del Paso 3 | Todas se trazan a KPI de [[E2-03b-KPI-Definicion-Requisitos]], [[E2-03c-KPI-Validacion]] o [[E2-03d-KPI-Gestion-Riesgos]] (páginas desarrolladas), indicando impacto **directo** o **indirecto/habilitador**. |
| Nombre, naturaleza, descripción, proceso y KPI por práctica | Documentados en la sección 2 de esta página. |
| Fuentes de referencia (clase y CMMI) | Indicadas en el campo **Referentes** de cada práctica y en la sección 8. |

---

## 8. Referencias

- **ISO/IEC/IEEE 12207:2017:** Gestión de Riesgos (6.3.4), Evaluación y Control del Proyecto (6.3.2), Medición (6.3.7), Aseguramiento de la Calidad (6.3.8), Definición de Requisitos del Sistema/Software (6.4.3), Implementación (6.4.7), Integración (6.4.8) y Verificación (6.4.9).
- **CMMI-DEV v1.3:** VER (SG 1, SG 2 y SG 3; en particular SP 2.1–2.3), RD (SP 3.3–3.4), REQM (SP 1.4), RSKM (SP 3.2), PMC (SP 1.3 y SG 2), CAR, OPF y CM. El equipo aplica estas prácticas en el marco de **GG 2 (proceso administrado)**, coherente con el nivel de madurez declarado en la Entrega 1 y con el *tailoring* de RSKM ya justificado en [[05a-Intro-Gestion-Riesgos]] y [[07e-Proceso-Gestion-Riesgos]].
- **Prácticas vistas en clase:** revisión por pares, integración continua, automatización de pruebas, gestión visual con tablero Kanban, retrospectivas, Kaizen y análisis de causa raíz con los 5 porqués.
- **Páginas internas:** [[E2-03b-KPI-Definicion-Requisitos]], [[E2-03c-KPI-Validacion]], [[E2-03d-KPI-Gestion-Riesgos]], [[E2-04a-Ciclo-PDCA]], [[03a-Mapa-Procesos-Caracterizacion]], [[04c-Modelo-Ciclo-Vida]], [[07c‐Proceso‐Validacion]], [[07d‐Proceso‐Definicion‐Requisitos]], [[07e-Proceso-Gestion-Riesgos]] y [[08a-PMP]].

<!-- Revisión completa -->

<!-- Revisión  Correcta Juan José -->  