# 05a Intro Gestion Riesgos

Andy AM edited this page on Oct 17 · [1 revision](#)

---

## Paso 5.1 — Introducción a la Gestión de Riesgos

Redactar una breve introducción de cómo el equipo abordará la gestión de riesgos, mediante un ejercicio de *tailoring* de los procesos correspondientes de la norma de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y prácticas específicas y genéricas del CMMI asociados a dicho proceso.

> Este ejercicio debe ser liderado por un (1) integrante del equipo, distinto de quienes lideren los ejercicios de *tailoring* de los Pasos 6 y 7, de modo que — entre este paso, el Paso 6 y los tres (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes del equipo realice un ejercicio completo e independiente de *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

**Responsable del ejercicio:** Santiago Castro Herrera

---

## 1. Introducción

### 1.1 Propósito del documento

Este documento describe cómo se lleva a cabo, bajo criterios normativos, el proceso de gestión de riesgos del proyecto ScreenReader (Paso 5 de la Entrega 1). Su resultado es un Registro de Riesgos que establece la línea base de riesgos, la cual alimenta el cronograma, las reservas de contingencia y de gestión (Paso 6) y las cláusulas del contrato (Paso 8).

ScreenReader es una aplicación de texto a voz para personas con discapacidad visual. En este dominio un fallo es especialmente grave porque el usuario no tiene un canal alterno para detectarlo: si el OCR omite un párrafo, si el orden de lectura se altera o si la voz tarda en arrancar, la persona no puede verificarlo. Por eso el equipo prioriza los riesgos de exactitud de lectura, accesibilidad, rendimiento (inicio de lectura en menos de 3 s) y privacidad de los documentos cargados.

### 1.2 Documentos complementarios de esta sección

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| Issues [RSG-XX] (label `riesgo`) + vista "Registro de Riesgos" del Project | Los 16 riesgos con causa, efecto, responsable, análisis cualitativo, estrategia y plan de acción | Resultado del proceso (línea base de riesgos) |
| 02a a 02e | Requisitos, actores, necesidades e interfaces | Fuente de riesgos (requisitos no funcionales, terceros) |
| 04b-Declaracion-Alcance | Alcance, EDT, restricciones | Fuente de riesgos de alcance y de entregables |
| 06a-Intro-Estimacion, 06b-Presupuesto-Curva-S | Estimación, cronograma, reservas | Reciben los riesgos como insumo de las reservas |
| 07a-Aplicacion-Normativa | Procesos críticos | Los riesgos más altos orientan la selección de causas raíz |
| 08b-Contrato | Cláusulas | Se adaptan a los riesgos (alcance, penalizaciones) |

---

## 2. Uso y adaptación de las normas (tailoring)

### 2.1 ISO/IEC/IEEE 12207:2017: proceso 6.3.4 Risk Management

**Contexto que justifica la adaptación.** El proyecto es académico: no hay una organización con política corporativa de riesgos, ni cartera de proyectos, ni cliente real con quien acordar umbrales de tolerancia, y la rúbrica no exige análisis cuantitativo. Por ello se aplican las actividades que pueden ejecutarse con la información disponible y se simplifican las que presuponen estructura organizacional.

| Actividad de 6.3.4.3 | Decisión | Justificación |
|---|---|---|
| a) Planificar la gestión de riesgos (tareas a.1 y a.2) | Se aplica completa | Sin estrategia y contexto (categorías, supuestos, restricciones) no hay criterio común para identificar ni priorizar. |
| b) Gestionar el perfil de riesgo (tareas b.1 a b.3) | Se aplica | Se definen umbrales de aceptación (b.1), el Registro de Riesgos hace de perfil de riesgo (b.2) y se comparte con el equipo al cierre de cada hito (b.3). |
| c) Analizar los riesgos (tareas c.1 a c.4) | Se aplica, solo análisis cualitativo | Probabilidad × impacto contra los umbrales. No se hace análisis cuantitativo, conforme a la rúbrica. |
| d) Tratar los riesgos (tareas d.1 a d.4) | Parcial | Se identifican alternativas y se define el plan por riesgo; la implementación real y la coordinación de acciones se limitan a lo que cabe en la entrega. Los riesgos aceptados fuera de umbral se vigilan como prioridad alta (d.3). |
| e) Monitorear los riesgos (tareas e.1 a e.3) | Parcial | Revisión del estado de los riesgos, de sus disparadores y de riesgos nuevos en cada hito (e.1 y e.3); no se mide formalmente la efectividad de los tratamientos (e.2). |

**Resultados esperados (6.3.4.2, a a e).** Se usan como criterios de salida del proceso y se verifican así:

| Resultado de 6.3.4.2 | Evidencia en el proyecto |
|---|---|
| a) Riesgos identificados | Issues [RSG-01] a [RSG-16] |
| b) Riesgos analizados | Campos probabilidad, impacto, puntaje y nivel de cada issue |
| c) Opciones de tratamiento identificadas, priorizadas y seleccionadas | Campo estrategia de respuesta y orden por nivel (crítico a bajo) |
| d) Tratamiento apropiado implementado | Plan de acción y plan de contingencia (implementación acotada, ver 2.1 d) |
| e) Riesgos evaluados para valorar cambios de estado y avance del tratamiento | Revisión por hito y comentarios en los issues |

Procesos relacionados que se referencian sin desarrollarlos aquí: 6.3.1 Project Planning (los riesgos alimentan cronograma y reservas), 6.3.2 Project Assessment and Control (seguimiento) y 6.3.3 Decision Management (elección de la estrategia de respuesta).

### 2.2 CMMI: objetivo y prácticas genéricas

Se persigue **GG 2 Institucionalizar un proceso administrado**, porque el propósito es que la gestión de riesgos sea planificada, tenga recursos y responsables, y no dependa de la capacidad individual de algún integrante.

| Práctica genérica | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|
| GP 2.2 Planificar el proceso | Definir cómo se ejecutará el proceso | Esta página es el plan: pasos secuenciales y criterio de salida (Registro de Riesgos aprobado). |
| GP 2.3 Proveer Recursos | Disponer de los recursos | GitHub (wiki, Issues, Project), horas de trabajo del equipo y los documentos guía del curso. |
| GP 2.4 Asignar responsabilidades | Designar responsables | Un responsable (Assignee) por riesgo; los roles se caracterizan en la narrativa. |
| GP 2.6 Administrar la configuración | Controlar versiones y líneas base | Historial de wiki e Issues; la línea base de riesgos se aprueba por el equipo y los cambios se justifican con comentario en el Issue. |
| GP 2.7 Identificar e involucrar a los interesados | Determinar quiénes intervienen y cómo | Interesados hipotéticos (usuarios con discapacidad visual, instituciones, ONG, administrador); el docente, monitor o la IA aclaran dudas como si fueran el cliente. |

**Prácticas genéricas no seleccionadas:**

- **GP 2.1** Establecer políticas organizacionales (no se detallan aspectos organizacionales dado el alcance de la entrega).
- **GP 2.5** Entrenar al personal (la capacitación no se trata como práctica del proceso; la falta de experiencia en OCR/TTS se aborda como riesgo, RSG-12).
- **GP 2.8** Monitorear y controlar los procesos y **GP 2.10** Revisar el estado con la alta gerencia (el monitoreo formal del proceso y la revisión con la dirección no se abordan en esta entrega; el monitoreo de los riesgos mismos sí se cubre con SP 3.2 y PMC SP 1.3).
- **GP 2.9** Evaluar adhesión objetivamente (se sustituye por la revisión cruzada del Paso 8).

Como RSKM pertenece al nivel de madurez 3, el modelo contempla además **GG 3 Institucionalizar un proceso definido** (GP 3.1 Establecer un proceso definido, GP 3.2 Recolectar información para mejoras). Se excluye porque presupone un proceso estándar organizacional y mejora continua, que no existen en un proyecto académico de una sola ejecución. Esta brecha se declara también en el PMP (Paso 8).

### 2.3 CMMI: área de proceso Gestión del Riesgo (RSKM)

Esta área plantea un enfoque sistemático para planear, anticipar y mitigar riesgos y así minimizar su impacto en el proyecto. Se seleccionan los tres objetivos específicos y sus siete prácticas, con alcance acotado.

| Objetivo / práctica | Aplicación |
|---|---|
| **SG 1 Preparar la Gestión del Riesgo** | Aplica |
| SP 1.1 Determinar Fuentes y Categorías de Riesgo | Aplica: cinco categorías (técnico, calidad/accesibilidad, seguridad y legal, externo, gestión). |
| SP 1.2 Definir Parámetros de Riesgo | Aplica: escalas de probabilidad e impacto (1 a 5) y umbrales de tratamiento. |
| SP 1.3 Establecer una Estrategia para la Gestión del Riesgo | Aplica: estrategia descrita en la narrativa, con evitar/transferir/mitigar/aceptar. |
| **SG 2 Identificar y Analizar Riesgos** | Aplica |
| SP 2.1 Identificar Riesgos | Aplica: a partir del enunciado, la extensión del Paso 1, los requisitos y el EDT. |
| SP 2.2 Evaluar, Categorizar y Priorizar Riesgos | Aplica: puntaje P × I y nivel (crítico, alto, moderado, bajo). |
| **SG 3 Mitigar Riesgos** | Aplica |
| SP 3.1 Desarrollar Planes de Mitigación de Riesgo | Aplica: plan de acción y de contingencia por riesgo. |
| SP 3.2 Implementar Planes de Mitigación de Riesgo | Aplica con profundidad acotada: se define el procedimiento de seguimiento; la ejecución se extiende más allá de la entrega. |

### 2.3b Prácticas relacionadas del nivel 2 (referenciadas, no desarrolladas)

RSKM es una evolución de las prácticas básicas de manejo de riesgo del nivel 2. Se referencian porque explican de dónde parte el ejercicio.

| Práctica | Relación con este ejercicio |
|---|---|
| PP SP 2.2 Identificar los riesgos del proyecto | Es la práctica básica de la que RSKM es evolución; aquí se cubre con SP 2.1 de RSKM. |
| PMC SP 1.3 Monitorear los riesgos del proyecto | Se cubre de forma acotada con la revisión de riesgos por hito (6.3.4.3 e). |

### 2.4 Correspondencia entre ambas normas

| ISO/IEC/IEEE 12207:2017 (6.3.4.3) | CMMI RSKM |
|---|---|
| a) Planificar la gestión de riesgos | SG 1 (SP 1.1, 1.2, 1.3) |
| b) Gestionar el perfil de riesgo | SP 1.2 (umbrales) y SP 2.2 (perfil priorizado) |
| c) Analizar los riesgos | SG 2 (SP 2.1, 2.2) |
| d) Tratar los riesgos | SG 3 (SP 3.1, 3.2) |
| e) Monitorear los riesgos | SP 3.2 (parcial) y PMC SP 1.3 del nivel 2 |

### 2.5 Citas textuales de las cláusulas seleccionadas

**6.3.4.1 Propósito:** El objetivo del proceso de Gestión de Riesgos es identificar, analizar, tratar y monitorear los riesgos de forma continua.

> El proceso de Gestión de Riesgos es un proceso continuo para abordar sistemáticamente los riesgos a lo largo del ciclo de vida de un producto o servicio.

**6.3.4.2 Resultados**

> As a result of the successful implementation of the Risk Management process:
> a) Risks are identified.
> b) Risks are analyzed.
> c) Risk treatment options are identified, prioritized, and selected.
> d) Appropriate treatment is implemented.
> e) Risks are evaluated to assess changes in status and progress in treatment.

**6.3.4.3 a) Plan risk management.**

> This activity consists of the following tasks:
> 1) Define the risk management strategy.
> NOTE This includes the risk management process of supply chain suppliers and describes how risks from suppliers will be raised to the next level(s) for incorporation in the project risk process.
> 2) Define and record the context of the Risk Management process.

**6.3.4.3 b) Manage the risk profile.**

> This activity consists of the following tasks:
> 1) Define and record the risk thresholds and conditions under which a level of risk may be accepted.
> 2) Establish and maintain a risk profile.
> 3) Periodically provide the relevant risk profile to stakeholders based upon their needs.

**6.3.4.3 c) Analyze risks.**

> This activity consists of the following tasks:
> 1) Identify risks in the categories described in the risk management context.
> 2) Estimate the likelihood of occurrence and consequences of each identified risk.
> 3) Evaluate each risk against its risk thresholds.
> 4) For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures.

**6.3.4.3 d) Treat risks.**

> This activity consists of the following tasks:
> 1) Identify recommended alternatives for risk treatment.
> 2) Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable.
> 3) When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed.
> 4) Once a risk treatment is selected, coordinate management action.

**6.3.4.3 e) Monitor risks.**

> This activity consists of the following tasks:
> 1) Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed.
> 2) Implement and monitor measures to evaluate the effectiveness of risk treatments.
> 3) Continually monitor for the emergence of new risks and sources throughout the life cycle.

**CMMI, área de proceso Gestión del Riesgo (RSKM)**

> **Propósito del área RSKM:** Esta área es una evolución de las prácticas básicas de manejo de riesgo incluidas en Planificación del Proyecto (PP) y Monitoreo y Control del Proyecto (PMC) pertenecientes al nivel 2. Aquí se plantea un enfoque sistemático para planear, anticipar y mitigar riesgos para proactivamente minimizar su impacto en el proyecto.

- **SG 1 Preparar la Gestión del Riesgo**
  - SP 1.1 Determinar Fuentes y Categorías de Riesgo
  - SP 1.2 Definir Parámetros de Riesgo
  - SP 1.3 Establecer una Estrategia para la Gestión del Riesgo
- **SG 2 Identificar y Analizar Riesgos**
  - SP 2.1 Identificar Riesgos
  - SP 2.2 Evaluar, Categorizar y Priorizar Riesgos
- **SG 3 Mitigar Riesgos**
  - SP 3.1 Desarrollar Planes de Mitigación de Riesgo
  - SP 3.2 Implementar Planes de Mitigación de Riesgo
- **PP SP 2.2 y PMC SP 1.3:** SP 2.2 Identificar los riesgos del proyecto, SP 1.3 Monitorear los riesgos del proyecto
- **GG 2 Institucionalizar un proceso administrado**
  - GP 2.2 Planificar el proceso
  - GP 2.3 Proveer Recursos
  - GP 2.4 Asignar responsabilidades
  - GP 2.5 Entrenar al personal
  - GP 2.6 Administrar la configuración
  - GP 2.7 Identificar e involucrar a los interesados
- **GG 3 (GP 3.1 y GP 3.2)**
  - GP 3.1 Establecer un proceso definido
  - GP 3.2 Recolectar información para mejoras

### 2.6 Adaptaciones y brechas declaradas

La ISO 12207 presupone una organización con política de riesgo y gestión de cartera; aquí el equipo actúa como consultora y el apetito de riesgo se fija a nivel de proyecto. Del CMMI se omiten las prácticas genéricas de institucionalización que exigen estructura organizacional, monitoreo formal y evaluación independiente (GP 2.1, 2.5, 2.8, 2.9 y 2.10) y el objetivo genérico GG 3, por ser un proyecto académico de duración acotada.

La nota de la actividad c) de 6.3.4.3 indica que las estrategias de tratamiento incluyen, sin limitarse a ello, eliminar el riesgo, reducir su probabilidad o severidad y aceptarlo. Por eso el equipo usa **evitar** (eliminar), **mitigar** (reducir), **aceptar** y además **transferir**, que es una adaptación razonada a un proyecto con terceros y contrato.

El ejercicio toma como referencia la edición 2017 de la norma, que es la exigida por el curso. Existe una segunda edición (2026-04) que la reemplaza y revisó, entre otros, el proceso de gestión de riesgos; si el curso migrara a ella habría que revisar las tareas de 6.3.4.3. Se declara además el proceso de adaptación de la propia norma (conformidad adaptada y Anexo A), de modo que las exclusiones de este documento quedan registradas como decisiones de *tailoring* y no como omisiones. Estas brechas se declaran también en el PMP (Paso 8).

---

## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

Entre paréntesis se indica la cláusula que respalda cada decisión.

### 3.1 Institucionalización: un proceso planificado, con recursos y responsables

Antes de identificar un solo riesgo, el equipo decidió que la gestión de riesgos no dependería de la buena voluntad de cada integrante, sino de un proceso administrado (GG 2). Esta página es el plan: define los pasos, su orden y el criterio de salida, que es un Registro de Riesgos aprobado por los cinco integrantes (GP 2.2). Como recursos se declararon GitHub (wiki, Issues y Project), cuatro sesiones de trabajo del equipo y los documentos guía del curso (GP 2.3). Las responsabilidades se repartieron por categoría: Santiago, como gerente de proyecto, es dueño del registro y convoca las revisiones; Juan Jose responde por los riesgos técnicos (OCR, TTS, parsing); Santiago por calidad y accesibilidad; Samuel por seguridad, legal y terceros; y Daniel por gestión y cronograma. Cada riesgo tiene además un Assignee (GP 2.4).

Los interesados son hipotéticos: personas con discapacidad visual, instituciones educativas y bibliotecas, organizaciones que trabajan por sus derechos y el administrador del sistema. El docente, el monitor o la IA responden las dudas como si fueran el cliente para verificar que los riesgos de usabilidad y accesibilidad estén bien representados (GP 2.7).

### 3.2 Planificación: contexto, categorías, escalas y umbrales

Se ejecuta la actividad de planificación de la ISO 12207 (6.3.4.3 a, tareas a.1 y a.2) y la definición de umbrales (6.3.4.3 b.1), junto con SG 1 del CMMI. Primero se determinaron las fuentes y categorías de riesgo (SP 1.1): técnico (TEC), calidad y accesibilidad (CAL), seguridad y legal (SEG), externo y terceros (EXT) y gestión (GES). Luego se definieron los parámetros (SP 1.2): probabilidad e impacto en escala de 1 a 5, donde el impacto se mide sobre el alcance y la calidad, el cronograma y la experiencia del usuario. El puntaje es P × I y define el nivel: crítico (15 a 25), alto (10 a 14), moderado (5 a 9) y bajo (1 a 4). Los niveles bajo y moderado pueden aceptarse con monitoreo; los altos y críticos exigen tratamiento.

La estrategia de gestión (SP 1.3 y tarea a.1) es la siguiente: los riesgos críticos exigen respuesta obligatoria (evitar, mitigar o transferir) y revisión semanal; los altos requieren un plan de acción con responsable y revisión por hito; los moderados se mitigan o se aceptan con monitoreo; y los bajos se aceptan. Cada riesgo lleva un disparador observable que indica cuándo activar su plan de contingencia.

### 3.3 Identificación y análisis

Se ejecuta el manejo del perfil de riesgo y el análisis (6.3.4.3 b y c) con SG 2 del CMMI. Para identificar los riesgos (tarea c.1 y SP 2.1, que evoluciona la práctica básica PP SP 2.2) el equipo recorrió el enunciado, la extensión del Paso 1, los requisitos del Paso 2 y el EDT del Paso 4, aplicando las categorías anteriores como lista de verificación. Cada riesgo se registró como un Issue [RSG-XX] con el formulario Riesgo (label `riesgo`), y la vista "Registro de Riesgos" del Project mantiene el perfil de riesgo visible (tarea b.2).

El análisis fue cualitativo: cada integrante propuso probabilidad e impacto por separado y el equipo concilió los valores en una sesión (tarea c.2), se evaluó cada riesgo contra los umbrales (c.3) y se definieron las estrategias recomendadas para los que no los cumplen (c.4), lo que permitió evaluar, categorizar y priorizar (SP 2.2). El resultado son 16 riesgos: 5 críticos, 8 altos y 3 moderados. Los críticos son el fallo del OCR en documentos escaneados (RSG-01), el incumplimiento del inicio de lectura en menos de 3 s (RSG-03), la falta de usuarios con discapacidad visual para las pruebas (RSG-07), la subestimación del esfuerzo de OCR e IA (RSG-12) y la ambigüedad de los requisitos de tiempo (RSG-14). Este último surge porque el enunciado fija el inicio de lectura en menos de 3 s en los requisitos no funcionales y, en los de calidad, un tiempo máximo de respuesta de 2 s, sin definir qué se mide ni con qué documento. Aclarar este punto es una de las primeras acciones del plan.

### 3.4 Tratamiento

Se ejecuta la actividad de tratamiento (6.3.4.3 d) con SG 3 del CMMI. Para cada riesgo se identifican alternativas, se elige una estrategia (evitar, transferir, mitigar o aceptar), se redacta un plan de acción y un plan de contingencia (tarea d.1 y SP 3.1). Por ejemplo, para RSG-03 se mitiga leyendo por fragmentos (comenzar a hablar con la primera página mientras se procesa el resto), y la contingencia es un aviso de audio de "preparando documento". Para RSG-09 se transfiere parte del riesgo con un acuerdo de servicio del proveedor y se mantiene un motor local de respaldo. Para RSG-08 se evita la fuga de datos procesando localmente y sin conservar documentos más allá de la sesión. Los riesgos que el equipo decida aceptar aun fuera de umbral se tratan como prioridad alta y se vigilan en cada revisión (tarea d.3).

La implementación (tarea d.2 y SP 3.2) se limita a lo que cabe en la entrega: se asigna el seguimiento a cada responsable y se define cuándo se revisa cada disparador. Los riesgos críticos y altos alimentan las reservas de contingencia y de gestión del presupuesto y el cronograma (Paso 6), en línea con lo que la propia norma prevé para las tareas de cronograma y presupuesto de 6.3.1.

### 3.5 Monitoreo y línea base

Se ejecuta de forma parcial la actividad de monitoreo (6.3.4.3 e). En cada hito, cada responsable revisa el estado de sus riesgos y sus disparadores, y el equipo busca riesgos nuevos (tareas e.1 y e.3), lo que cubre de forma acotada PMC SP 1.3 y SP 3.2 de RSKM. Además, como no hay una organización que audite el proceso, cada integrante lee los riesgos de los demás buscando contradicciones con los requisitos, el alcance y el cronograma, y comenta en el Issue. Superada la revisión, el equipo aprueba por mutuo acuerdo la línea base de riesgos. Desde ese momento el historial de la wiki y de los Issues permite reconstruir qué se aprobó, y cualquier cambio posterior se justifica con un comentario en el Issue del riesgo (GP 2.6).

### 3.6 Resultado

Al terminar, el equipo cuenta con categorías, escalas y umbrales definidos, 16 riesgos con responsable, análisis cualitativo, estrategia, plan de acción y contingencia, y una línea base aprobada por los cinco integrantes. El proceso quedó documentado, con responsables y recursos, de modo que otra persona del equipo podría repetirlo: esa es la diferencia entre "listar riesgos" y tener un proceso de gestión de riesgos administrado (GG 2).

---

## 4. Anexo: resumen del Registro de Riesgos (línea base)

El detalle completo de cada riesgo está en los Issues [RSG-XX].

| ID | Riesgo | Cat. | P | I | Punt. | Nivel | Estrategia |
|---|---|---|---|---|---|---|---|
| RSG-01 | OCR falla en documentos escaneados o imágenes | TEC | 4 | 4 | 16 | Crítico | Mitigar |
| RSG-02 | Lectura incorrecta o poco natural | TEC | 3 | 4 | 12 | Alto | Mitigar |
| RSG-03 | No se cumple el inicio de lectura en menos de 3 s | CAL | 4 | 4 | 16 | Crítico | Mitigar |
| RSG-04 | Orden de lectura erróneo por documentos sin estructura | TEC | 4 | 3 | 12 | Alto | Mitigar |
| RSG-05 | Incompatibilidad multiplataforma o con lectores existentes | TEC | 3 | 4 | 12 | Alto | Mitigar |
| RSG-06 | Comandos de voz poco fiables | TEC | 3 | 3 | 9 | Moderado | Mitigar |
| RSG-07 | Sin acceso a usuarios con discapacidad visual para pruebas | CAL | 3 | 5 | 15 | Crítico | Mitigar |
| RSG-08 | Exposición de documentos o datos personales | SEG | 2 | 5 | 10 | Alto | Evitar |
| RSG-09 | Dependencia de APIs o servicios de terceros | EXT | 3 | 4 | 12 | Alto | Transferir |
| RSG-10 | Violación de derechos de autor o licencias | SEG | 2 | 4 | 8 | Moderado | Evitar |
| RSG-11 | Crecimiento de alcance (scope creep) | GES | 4 | 3 | 12 | Alto | Mitigar |
| RSG-12 | Subestimación del esfuerzo de OCR e IA | GES | 4 | 4 | 16 | Crítico | Mitigar |
| RSG-13 | Baja disponibilidad o dependencia de un integrante | GES | 3 | 4 | 12 | Alto | Mitigar |
| RSG-14 | Requisitos ambiguos o contradictorios (3 s vs 2 s) | GES | 5 | 3 | 15 | Crítico | Evitar |
| RSG-15 | No se alcanza SUS > 68 ni satisfacción > 85 % | CAL | 3 | 4 | 12 | Alto | Mitigar |
| RSG-16 | Mantenibilidad: actualizaciones que interrumpen el servicio | TEC | 2 | 3 | 6 | Moderado | Mitigar |

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis cualitativo, estrategia, plan de acción) se lleva como Issues con label `riesgo` — ver vista "Registro de Riesgos" en el Project.

<!-- Revisado  ✅ -->

<!-- Revisión completa -->

<!-- Revisión  Correcta Juan José -->  