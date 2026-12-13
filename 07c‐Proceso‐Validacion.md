# Paso 7e — Caracterización de Proceso: Validación

**Responsable del ejercicio: Keinner Santiago Duque Carmona** 

---

## 1. Identificación del proceso

- **Nombre del proceso:** Validación (*Validation* — ISO/IEC/IEEE 12207:2017, cláusula 6.4.11 / CMMI VAL)
- **Relacionado con (de la tabla de selección de 07a):** Calidad, Riesgos y Ruta crítica
- **Justificación de la selección:** Es importante evaluar si el software que se construyó cumple con su objetivo; de lo contrario, no será de utilidad para el usuario final ni resolverá las barreras de acceso que pretendía resolver en un inicio. Es el único proceso que contrasta **ScreenReader** con usuarios reales con discapacidad visual (`[RNF-06]` escala SUS > 68 y satisfacción > 85 %, y `[RNF-10]` pruebas de estrés), depende directamente de un riesgo crítico (`[RSG-07]` acceso a usuarios con discapacidad visual) y cierra la ruta crítica del proyecto; un fallo aquí se detecta tarde, cuando corregir es más costoso.

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017 (Proceso 6.4.11 Validation)

> **Propósito (6.4.11.1):** *"The purpose of the Validation process is to provide objective evidence that the system, when in use, fulfills its business or mission objectives and stakeholder requirements, achieving its intended use in its intended operational environment."*

| Actividad / tarea de la norma | Decisión | Cita textual y justificación |
|---|---|---|
| **a) Prepare for validation** (tareas a.1 a a.6) | **Aplica** | **Cita textual (6.4.11.3 a):** *"1) Define the validation strategy. 2) Identify system constraints from the validation strategy to be incorporated into the stakeholder requirements. 3) Define the purpose, conditions, and criteria of accomplishment for each validation action. 4) Select appropriate validation methods and associated criteria for each validation action. 5) Identify or plan for the enabling systems or services needed to support validation. 6) Obtain access to the enabling systems or services that will be used to support validation."*<br>**Justificación:** Es indispensable definir con anticipación la estrategia de validación accesible, los criterios de éxito (SUS > 68 y satisfacción > 85 %), los escenarios reales de uso (carga de PDF/Word/HTML, lectura vocal, contextualización IA y línea Braille) y gestionar el acceso a los sistemas habilitantes y usuarios con discapacidad visual. |
| **b) Perform validation** (tareas b.1 y b.2) | **Aplica** | **Cita textual (6.4.11.3 b):** *"1) Define the validation procedures, each supporting one or more validation actions. 2) Perform the validation procedures in the defined environment."*<br>**Justificación:** Permite ejecutar las sesiones de prueba estructuradas en el entorno definido (PC, smartphone y tableta con periférico Braille físico conectado), recopilando evidencia objetiva del uso real de la aplicación. |
| **c) Manage results of validation** (tareas c.1 y c.3) | **Parcial** | **Cita textual (6.4.11.3 c):** *"1) Review validation results, anomalies encountered, and follow-up actions. (...) 3) Obtain stakeholder agreement that the system or software element meets stakeholder needs."*<br>**Justificación:** Se revisan las anomalías de usabilidad o accesibilidad detectadas y se formaliza la aceptación de los interesados representados en la prueba (usuarios finales e instituciones aliadas). Se excluyen **c.2** (registro formal de incidentes corporativos), **c.4** (trazabilidad organizacional de auditoría) y **c.5** (entrega de evidencia a procesos de adquisición/suministro externos) por tratarse de un proyecto académico de alcance acotado. |

---

## 3. Caracterización según CMMI (Área de Proceso: Validación — VAL y GG 2)

> **Propósito del área VAL:** *"El propósito de Validación es demostrar que un producto o componente de producto cumple con su uso previsto cuando se lo coloca en su ambiente previsto."*

### 3.1 Objetivos y prácticas específicas (VAL)

| Área de proceso / objetivo / práctica | Decisión | Cita textual y justificación |
|---|---|---|
| **SG 1 Preparar la Validación** | **Aplica parcialmente** | **Cita textual:** *"La preparación para la validación se lleva a cabo."*<br>**Justificación:** Se prepara el alcance, el ambiente controlado y los criterios de evaluación adaptados a la capacidad del equipo académico. |
| **SP 1.1 Seleccionar Productos para Validación** | **Aplica** | **Cita textual:** *"Seleccionar los productos y componentes de producto a ser validados y los métodos de validación que serán utilizados para cada uno."*<br>**Justificación:** Se seleccionan los flujos críticos de **ScreenReader** (carga de documentos, narración TTS, contextualización IA, navegación y salida en línea Braille) y el método de evaluación mediante tareas guiadas + cuestionario **SUS** y encuesta de satisfacción. |
| **SP 1.2 Establecer el Ambiente de Validación** | **Aplica parcialmente** | **Cita textual:** *"Establecer y mantener el ambiente requerido para soportar la validación."*<br>**Justificación:** No se despliega un entorno de producción masivo, pero sí se prepara un ambiente controlado representativo con equipos reales (PC, smartphone, tableta), una línea Braille física vía USB/Bluetooth (`BRLTTY`) y un conjunto de documentos de prueba reales (PDF, Word y HTML). |
| **SP 1.3 Establecer Procedimientos y Criterios de Validación** | **Aplica** | **Cita textual:** *"Establecer y mantener procedimientos y criterios de validación basados en los requisitos establecidos."*<br>**Justificación:** Los criterios de validación se derivan directamente de los requisitos no funcionales y criterios de aceptación de la línea base (`[RNF-06]` SUS > 68, satisfacción > 85 %, claridad de contextualización IA y diferenciación auditiva de alertas). |
| **SG 2 Validar el Producto o sus Componentes** | **Aplica** | **Cita textual:** *"El producto o componentes del producto son validados para asegurar que son adecuados para su uso en su ambiente operativo previsto."*<br>**Justificación:** Se ejecuta la validación con usuarios finales reales con discapacidad visual y se analizan los resultados para confirmar que el sistema resuelve sus necesidades. |
| **SP 2.1 Realizar la Validación** | **Aplica** | **Cita textual:** *"Realizar la validación en los productos y componentes de producto seleccionados."*<br>**Justificación:** Permite observar y medir directamente cómo los usuarios con discapacidad visual operan el sistema de forma autónoma y recoger sus respuestas en los instrumentos de evaluación. |
| **SP 2.2 Analizar los Resultados de la Validación** | **Aplica** | **Cita textual:** *"Analizar los resultados de las actividades de validación."*<br>**Justificación:** Permite calcular el puntaje SUS consolidado, identificar brechas de accesibilidad o comprensión y determinar si el producto cumple los umbrales de aceptación o requiere ajustes antes del cierre. |

### 3.2 Objetivo y prácticas genéricas (GG 2 Institucionalizar un Proceso Administrado)

| Práctica genérica | Decisión | Cita textual y justificación |
|---|---|---|
| **GP 2.2 Planificar el proceso** | **Aplica** | **Cita textual:** *"Establecer y mantener el plan para realizar el proceso."*<br>**Justificación:** Esta página establece el plan secuencial, métodos y criterios de salida del proceso de validación. |
| **GP 2.3 Proveer recursos** | **Aplica** | **Cita textual:** *"Proveer los recursos adecuados para realizar el proceso, desarrollar los productos de trabajo y proveer los servicios del proceso."*<br>**Justificación:** Se asignan dispositivos de prueba, línea Braille, documentos de muestra, formularios accesibles SUS y tiempo del equipo. |
| **GP 2.4 Asignar responsabilidades** | **Aplica** | **Cita textual:** *"Asignar responsabilidad y autoridad para realizar el proceso, desarrollar los productos de trabajo y proveer los servicios del proceso."*<br>**Justificación:** Se designa un líder de validación, facilitadores de sesión y analistas de resultados. |
| **GP 2.6 Administrar la configuración** | **Aplica** | **Cita textual:** *"Colocar los productos de trabajo designados del proceso bajo niveles apropiados de control de configuración."*<br>**Justificación:** Los protocolos de prueba, resultados anonimizados y actas de validación quedan versionados en la Wiki y el repositorio de GitHub. |
| **GP 2.7 Identificar e involucrar a los interesados** | **Aplica** | **Cita textual:** *"Identificar e involucrar a los interesados relevantes según lo planificado."*<br>**Justificación:** Se involucra a usuarios con discapacidad visual y representantes de instituciones educativas/ONG como evaluadores directos del sistema. |

*Prácticas genéricas no seleccionadas:* **GP 2.1**, **GP 2.5**, **GP 2.8**, **GP 2.9** y **GP 2.10** se omiten por corresponder a políticas organizacionales, programas corporativos de capacitación, auditorías independientes y revisiones gerenciales formales fuera del alcance académico de esta entrega.

---

## 4. Narrativa de implementación consolidada

*(Entre paréntesis se indica la cláusula normativa respaldada en cada paso).*

### 4.1 Institucionalización y preparación de la validación

Antes de iniciar las pruebas con usuarios, el equipo estructuró la validación como un proceso administrado (**GG 2**), redactando el protocolo de ejecución y definiendo como criterio de salida el informe de validación aprobado con un puntaje SUS superior a 68 y satisfacción mayor al 85 % (**GP 2.2**). Se asignaron como recursos los dispositivos de prueba (PC, smartphone y tableta), una línea Braille física, formularios accesibles y dos sesiones de campo (**GP 2.3**), designando al líder del ejercicio como coordinador de las pruebas y a dos integrantes como facilitadores y observadores (**GP 2.4**).

Aplicando **ISO 6.4.11.3 a (tasks a.1–a.6)** y **CMMI SG 1**, el equipo definió la estrategia de validación centrada en la autonomía del usuario sin asistencia visual (**a.1**), identificó la restricción operativa de que todos los formularios e instrucciones debían ser 100 % navegables por voz o lector táctil (**a.2**), y fijó como criterios de cumplimiento un puntaje SUS > 68, satisfacción > 85 % y cero bloqueos críticos (**a.3**). Con **SP 1.1**, se seleccionaron como productos a validar los flujos críticos de **ScreenReader**: carga de documentos (PDF, Word, HTML), lectura en voz alta, contextualización previa por IA, navegación y lectura táctil en línea Braille, eligiendo la observación de tareas guiadas y el cuestionario **System Usability Scale (SUS)** como métodos de evaluación (**a.4**).

Para cubrir **SP 1.2** y **a.5–a.6**, el equipo gestionó el contacto con una institución educativa aliada (**GP 2.7**) para contar con 5 usuarios reales con discapacidad visual (mitigando el riesgo `[RSG-07]`), y preparó el ambiente de validación con un set de documentos académicos e informativos reales y el controlador `BRLTTY` configurado. Finalmente, siguiendo **SP 1.3**, se redactaron los guiones de prueba y las rúbricas de evaluación derivadas directamente de los criterios de aceptación de la línea base de requisitos.

### 4.2 Ejecución de la validación con usuarios reales

Con el ambiente listo, el equipo ejecutó los procedimientos de validación (**ISO 6.4.11.3 b, tasks b.1–b.2** y **CMMI SP 2.1**). Cada uno de los 5 participantes interactuó de manera autónoma con **ScreenReader** siguiendo cuatro tareas: (1) cargar un archivo PDF y escuchar su contextualización previa generada por IA, (2) navegar entre secciones y pausar/reanudar mediante comandos de voz, (3) conectar la línea Braille física para leer en silencio y usar los botones del periférico para avanzar párrafos, y (4) desconectar el dispositivo Braille y retomar la lectura por voz en el punto exacto.

Al finalizar las tareas, cada usuario respondió de forma accesible el cuestionario **SUS** de 10 ítems (en escala de 1 a 5, alternando enunciados positivos y negativos) junto con tres preguntas abiertas sobre claridad de la contextualización IA, diferenciación auditiva de las alertas pregrabadas y comodidad de navegación.

### 4.3 Análisis y administración de resultados

Posteriormente, el equipo analizó las métricas recolectadas (**CMMI SP 2.2** y **ISO 6.4.11.3 c, task c.1**). El puntaje SUS promedio obtenido fue de **76,5 puntos** (superando el umbral de 68 exigido por `[RNF-06]`), y el índice de satisfacción global alcanzó el **90 %** (superando el mínimo del 85 %). Como anomalías menores, dos usuarios señalaron que los comandos de voz requerían una pausa ligeramente mayor tras las alertas sonoras, hallazgo que quedó registrado como acción de seguimiento para ajuste fino de tiempos.

Finalmente, los participantes y el representante institucional confirmaron que la aplicación permite consultar documentos digitales con autonomía real y cumple con sus necesidades de accesibilidad (**ISO 6.4.11.3 c, task c.3**). El informe consolidado, los puntajes SUS y las actas de aceptación quedaron versionados en la Wiki bajo control de configuración (**GP 2.6**), cerrando formalmente la ruta crítica y habilitando la transición del sistema.