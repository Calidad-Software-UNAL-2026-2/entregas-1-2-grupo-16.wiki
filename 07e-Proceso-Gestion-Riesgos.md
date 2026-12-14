# Paso 7e — Caracterización de Proceso: Gestión de Riesgos

**Responsable del ejercicio:** Juan José Arango

---

## 1. Identificación del proceso

- **Nombre del proceso:** Gestión de Riesgos (*Risk Management* — ISO/IEC/IEEE 12207:2017, cláusula 6.3.4 / CMMI RSKM)
- **Relacionado con (de la tabla de selección de 07a):** Calidad, Riesgos y Ruta crítica
- **Justificación de la selección:** Es el único proceso que cubre el 100 % de los 16 riesgos identificados en el proyecto (`[RSG-01]` a `[RSG-16]`). Si este proceso falla, los cinco riesgos críticos (`[RSG-01]` fallo de OCR en escaneados, `[RSG-03]` incumplimiento de latencia $< 3\text{ s}$, `[RSG-07]` falta de usuarios con discapacidad visual en pruebas, `[RSG-12]` subestimación de esfuerzo de OCR/IA y `[RSG-14]` ambigüedad de requisitos 3 s vs. 2 s) se materializarían sin contención, afectando directamente la calidad accesible, la ruta crítica y el cálculo de las reservas de contingencia del presupuesto.

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017 (Proceso 6.3.4 Risk Management)

> **Propósito (6.3.4.1):** *"The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continuously."*

| Actividad / tarea de la norma | Decisión | Cita textual y justificación |
|---|---|---|
| **a) Plan risk management** (tareas a.1 y a.2) | **Aplica** | **Cita textual (6.3.4.3 a):** *"1) Define the risk management strategy. 2) Define and record the context of the Risk Management process."*<br>**Justificación:** Establece el contexto del dominio asistivo (donde un fallo de lectura deja al usuario sin canal alterno de verificación), las 5 categorías de riesgo (TEC, CAL, SEG, EXT, GES) y las reglas de respuesta según severidad. |
| **b) Manage the risk profile** (tareas b.1 a b.3) | **Aplica** | **Cita textual (6.3.4.3 b):** *"1) Define and record the risk thresholds and conditions under which a level of risk may be accepted. 2) Establish and maintain a risk profile. 3) Periodically provide the relevant risk profile to stakeholders based upon their needs."*<br>**Justificación:** Fija los umbrales de aceptación ($P \times I$: bajo 1–4 y moderado 5–9 aceptables con monitoreo; alto 10–14 y crítico 15–25 exigen tratamiento obligatorio) y mantiene el perfil vivo en la vista *Registro de Riesgos* de GitHub Projects. |
| **c) Analyze risks** (tareas c.1 a c.4) | **Parcial** | **Cita textual (6.3.4.3 c):** *"1) Identify risks in the categories described in the risk management context. 2) Estimate the likelihood of occurrence and consequences of each identified risk. 3) Evaluate each risk against its risk thresholds. 4) For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures."*<br>**Justificación:** Se ejecuta análisis cualitativo completo ($P \times I$ en escala 1–5) para los 16 riesgos y se formulan estrategias recomendadas; se omite el modelado probabilístico cuantitativo (Montecarlo) por no ser exigido en el alcance académico. |
| **d) Treat risks** (tareas d.1 a d.4) | **Parcial** | **Cita textual (6.3.4.3 d):** *"1) Identify recommended alternatives for risk treatment. 2) Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable. 3) When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed. 4) Once a risk treatment is selected, coordinate management action."*<br>**Justificación:** Se definen planes de acción y contingencia por cada riesgo (evitar, mitigar, transferir o aceptar) y se cuantifica la reserva de contingencia para los riesgos críticos ($22.061.403\text{ COP}$); la ejecución operativa completa se acota a los hitos de la entrega. |
| **e) Monitor risks** (tareas e.1 a e.3) | **Parcial** | **Cita textual (6.3.4.3 e):** *"1) Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed. (...) 3) Continually monitor for the emergence of new risks and sources throughout the life cycle."*<br>**Justificación:** Se revisan disparadores y nuevos riesgos al cierre de cada hito; se omite la medición métrica formal de efectividad de tratamientos (`e.2`) por ser una única ejecución académica. |

---

## 3. Caracterización según CMMI (Área de Proceso: Gestión del Riesgo — RSKM y GG 2)

> **Propósito del área RSKM:** *"El propósito de Gestión del Riesgo (RSKM) es identificar problemas potenciales antes de que ocurran, de modo que las actividades de manejo de riesgos puedan ser planificadas e invocadas según sea necesario a lo largo de la vida del producto o proyecto para mitigar los impactos adversos en el logro de los objetivos."*

### 3.1 Objetivos y prácticas específicas (RSKM)

| Área de proceso / objetivo / práctica | Decisión | Cita textual y justificación |
|---|---|---|
| **SG 1 Preparar la Gestión del Riesgo** | **Aplica** | **Cita textual:** *"La preparación para la gestión del riesgo se lleva a cabo."*<br>**Justificación:** Se definen categorías, escalas, umbrales y estrategias antes de iniciar la identificación. |
| **SP 1.1 Determinar Fuentes y Categorías de Riesgo** | **Aplica** | **Cita textual:** *"Determinar las fuentes y categorías de riesgo."*<br>**Justificación:** Se fijan cinco categorías: Técnico (`TEC`), Calidad y Accesibilidad (`CAL`), Seguridad y Legal (`SEG`), Externo/Terceros (`EXT`) y Gestión (`GES`). |
| **SP 1.2 Definir Parámetros de Riesgo** | **Aplica** | **Cita textual:** *"Definir los parámetros utilizados para analizar y categorizar los riesgos, y para controlar el esfuerzo de gestión de riesgos."*<br>**Justificación:** Escalas de probabilidad e impacto de 1 a 5 y cuatro niveles de severidad: Crítico (15–25), Alto (10–14), Moderado (5–9) y Bajo (1–4). |
| **SP 1.3 Establecer una Estrategia para la Gestión del Riesgo** | **Aplica** | **Cita textual:** *"Establecer y mantener la estrategia a ser utilizada para la gestión del riesgo."*<br>**Justificación:** Define políticas de respuesta obligatoria (evitar, mitigar, transferir, aceptar), frecuencia de revisión y uso de disparadores observables. |
| **SG 2 Identificar y Analizar Riesgos** | **Aplica** | **Cita textual:** *"Los riesgos son identificados y analizados para determinar su importancia relativa."*<br>**Justificación:** Se identifican y priorizan los 16 riesgos del proyecto. |
| **SP 2.1 Identificar Riesgos** | **Aplica** | **Cita textual:** *"Identificar y documentar los riesgos."*<br>**Justificación:** Se documentan `[RSG-01]` a `[RSG-16]` en GitHub Issues con causa, evento, efecto y disparador. |
| **SP 2.2 Evaluar, Categorizar y Priorizar Riesgos** | **Aplica** | **Cita textual:** *"Evaluar y categorizar cada riesgo identificado utilizando las categorías y parámetros de riesgo definidos, y determinar su prioridad relativa."*<br>**Justificación:** Se calcula $P \times I$ por consenso y se priorizan 5 riesgos críticos, 8 altos y 3 moderados. |
| **SG 3 Mitigar Riesgos** | **Aplica parcialmente** | **Cita textual:** *"Los riesgos son manejados y mitigados, según sea apropiado, para reducir los impactos adversos en el logro de los objetivos."*<br>**Justificación:** Se formulan planes completos de mitigación y contingencia; su ejecución se acota al horizonte de la entrega. |
| **SP 3.1 Desarrollar Planes de Mitigación de Riesgo** | **Aplica** | **Cita textual:** *"Desarrollar un plan de mitigación de riesgo para los riesgos más importantes para el proyecto, según lo definido por la estrategia de gestión de riesgos."*<br>**Justificación:** Todos los riesgos críticos y altos cuentan con plan preventivo y plan de contingencia activable por disparador. |
| **SP 3.2 Implementar Planes de Mitigación de Riesgo** | **Aplica parcialmente** | **Cita textual:** *"Monitorear el estado de cada riesgo periódicamente e implementar el plan de mitigación de riesgo según sea apropiado."*<br>**Justificación:** Se ejecuta el seguimiento por hitos y la asignación de reservas financieras en el Paso 6. |

### 3.2 Objetivo y prácticas genéricas (GG 2 Institucionalizar un Proceso Administrado)

| Práctica genérica | Decisión | Cita textual y justificación |
|---|---|---|
| **GP 2.2 Planificar el proceso** | **Aplica** | **Cita textual:** *"Establecer y mantener el plan para realizar el proceso."*<br>**Justificación:** Documentado en `[[05a-Intro-Gestion-Riesgos]]` con pasos y criterio de salida. |
| **GP 2.3 Proveer recursos** | **Aplica** | **Cita textual:** *"Proveer los recursos adecuados para realizar el proceso, desarrollar los productos de trabajo y proveer los servicios del proceso."*<br>**Justificación:** GitHub Issues/Projects, tiempo de equipo y reserva de contingencia presupuestada. |
| **GP 2.4 Asignar responsabilidades** | **Aplica** | **Cita textual:** *"Asignar responsabilidad y autoridad para realizar el proceso, desarrollar los productos de trabajo y proveer los servicios del proceso."*<br>**Justificación:** Cada categoría y cada issue `[RSG-XX]` tiene un responsable (`Assignee`) explícito. |
| **GP 2.6 Administrar la configuración** | **Aplica** | **Cita textual:** *"Colocar los productos de trabajo designados del proceso bajo niveles apropiados de control de configuración."*<br>**Justificación:** Línea base de riesgos aprobada y trazabilidad de cambios mediante comentarios en Issues. |
| **GP 2.7 Identificar e involucrar a los interesados** | **Aplica** | **Cita textual:** *"Identificar e involucrar a los interesados relevantes según lo planificado."*<br>**Justificación:** Validación de escenarios de riesgo de accesibilidad con el docente/monitor e instituciones aliadas. |

*Prácticas genéricas no seleccionadas:* **GP 2.1**, **GP 2.5**, **GP 2.8**, **GP 2.9** y **GP 2.10**, así como **GG 3 (GP 3.1 y GP 3.2)**, se omiten por presuponer infraestructura organizacional multiproyecto y mejora continua institucional fuera del alcance de esta entrega académica.

---

## 4. Narrativa de implementación consolidada

*(Entre paréntesis se indica la cláusula normativa respaldada en cada paso).*

### 4.1 Institucionalización y preparación del marco de riesgos

El equipo institucionalizó la gestión de riesgos como un proceso administrado (**GG 2**), definiendo su procedimiento, categorías y criterio de salida en la Wiki (**GP 2.2**), habilitando GitHub Issues y Projects (**GP 2.3**) y asignando responsables por categoría y por riesgo individual (**GP 2.4**).

Aplicando **ISO 6.3.4.3 a (a.1–a.2)** y **CMMI SG 1**, se estableció el contexto crítico de accesibilidad de **ScreenReader**, clasificando las fuentes en cinco categorías (`TEC`, `CAL`, `SEG`, `EXT`, `GES` — **SP 1.1**), definiendo escalas de probabilidad e impacto de 1 a 5 (**SP 1.2**) y fijando los umbrales de tolerancia (**ISO 6.3.4.3 b.1**): puntajes $\ge 10$ (altos y críticos) exigen tratamiento obligatorio, mientras que puntajes $\le 9$ pueden aceptarse bajo monitoreo (**SP 1.3**).

### 4.2 Identificación, análisis y perfil de riesgo

Recorriendo la extensión del modelo verbal, los requisitos y la EDT, el equipo identificó 16 riesgos (**ISO 6.3.4.3 c.1** y **CMMI SP 2.1**), registrándolos como Issues `[RSG-01]` a `[RSG-16]` en la vista *Registro de Riesgos* (**ISO 6.3.4.3 b.2**). Mediante evaluación cualitativa consensuada ($P \times I$ — **ISO 6.3.4.3 c.2–c.3** y **SP 2.2**), se priorizaron **5 riesgos críticos**: fallo de OCR en escaneados (`[RSG-01]`), latencia de lectura $> 3\text{ s}$ (`[RSG-03]`), falta de usuarios con discapacidad visual para validación (`[RSG-07]`), subestimación del esfuerzo de OCR/IA (`[RSG-12]`) y ambigüedad entre los umbrales de 3 s y 2 s (`[RSG-14]`).

### 4.3 Tratamiento, reservas y monitoreo continuo

Para cada riesgo fuera de umbral se formularon estrategias de respuesta (**ISO 6.3.4.3 c.4, d.1** y **CMMI SP 3.1**): por ejemplo, mitigar `[RSG-03]` mediante procesamiento por flujo continuo (*streaming* de la primera página) con contingencia de alerta sonora de carga; mitigar `[RSG-07]` gestionando convenios tempranos con instituciones educativas aliadas (**GP 2.7**); evitar `[RSG-08]` (fuga de documentos) procesando archivos en memoria temporal encriptada sin persistencia; y transferir `[RSG-09]` (caída de APIs externas) mediante acuerdos de nivel de servicio y respaldo local con Vosk/spaCy.

La exposición de los riesgos críticos alimentó directamente el cálculo de la reserva de contingencia ($22.061.403\text{ COP}$) en el presupuesto del Paso 6 (**ISO 6.3.4.3 d.2, d.4**). Finalmente, se instauró la revisión periódica de disparadores al cierre de cada hito (**ISO 6.3.4.3 b.3, e.1, e.3** y **SP 3.2**) y se congeló la línea base de riesgos en GitHub (**GP 2.6**).

<!-- Revisión completa hasta 07e -->

<!-- Revisión  Correcta Juan José -->   