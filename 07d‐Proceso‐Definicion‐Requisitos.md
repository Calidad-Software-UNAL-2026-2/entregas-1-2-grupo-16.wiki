# Paso 7d — Caracterización de Proceso: Definición de Requisitos del Sistema/Software

**Responsable del ejercicio: Santiago Castro Herrera** 

---

## 1. Identificación del proceso

- **Nombre del proceso:** Definición de Requisitos del Sistema/Software (*System/Software Requirements Definition* — ISO/IEC/IEEE 12207:2017, cláusula 6.4.3 / CMMI RD y REQM)
- **Relacionado con (de la tabla de selección de 07a):** Calidad, Riesgos y Ruta crítica
- **Justificación de la selección:** Es el proceso con más requisitos de calidad asociados: interviene en los 16 RNF, concentrando el 36,4 % de las relaciones en el análisis de Pareto. Además, es la causa raíz de dos riesgos críticos y altos: la ambigüedad entre los umbrales de 3 s y 2 s (`[RSG-14]`) y el crecimiento no controlado del alcance (`[RSG-11]`). Un error o ambigüedad aquí se propaga directamente al diseño, la verificación y la validación, y constituye la actividad que abre la ruta crítica del cronograma.

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017 (Proceso 6.4.3 System/Software Requirements Definition)

> **Propósito (6.4.3.1):** *"The purpose of the System/Software Requirements Definition process is to transform the stakeholder, user-oriented view of desired capabilities into a technical view of a solution that meets the operational needs of the user."*

| Actividad / tarea de la norma | Decisión | Cita textual y justificación |
|---|---|---|
| **a) Prepare for system/software requirements definition** (tareas a.1 a a.4) | **Aplica** | **Cita textual (6.4.3.3 a):** *"1) Define the functional boundary of the system in terms of the behavior and properties to be provided. 2) Define the requirements definition strategy. 3) Identify and plan for the necessary enabling systems or services needed to support system requirements definition. 4) Obtain access to the enabling systems or services that will be used to support system requirements definition."*<br>**Justificación:** Delimita la frontera funcional de **ScreenReader** (7 módulos, excluyendo edición documental y fabricación de hardware), fija la estrategia de especificación atómica y habilita GitHub Issues y Projects como sistemas de soporte. |
| **b) Define system/software requirements** (tareas b.1 a b.4) | **Aplica** | **Cita textual (6.4.3.3 b):** *"1) Define each function that the system is required to perform. 2) Define necessary implementation constraints. 3) Identify system/software requirements that relate to risks, criticality of the system, or critical quality characteristics. 4) Define system/software requirements and rationale."*<br>**Justificación:** Permite especificar los 38 requisitos funcionales, las restricciones tecnológicas (Python, `BRLTTY`, `louis`, WCAG 2.1 AA) y los 16 RNF críticos vinculados a latencia ($\le 2\text{ s}$ y $< 3\text{ s}$), disponibilidad ($99,5\%$), usabilidad ($\text{SUS} > 68$) y encriptación. |
| **c) Analyze system/software requirements** (tareas c.1 a c.3) | **Parcial** | **Cita textual (6.4.3.3 c):** *"1) Analyze the complete set of system/software requirements. 2) Define critical performance measures that enable the assessment of technical achievement. (...) 3) Feed back the analyzed requirements to applicable stakeholders for review."*<br>**Justificación:** Se verifica consistencia lógica interna (detectando la contradicción 3 s vs. 2 s en `[RSG-14]`) y se definen métricas de desempeño técnico (`c.1` y `c.2`), mientras que la validación con interesados (`c.3`) se realiza mediante revisión cruzada del equipo y consulta al docente/monitor por ser un entorno académico. |
| **d) Manage system/software requirements** (tareas d.1 a d.3) | **Parcial** | **Cita textual (6.4.3.3 d):** *"1) Obtain explicit agreement on the system/software requirements. 2) Maintain traceability of the system/software requirements. 3) Provide key information items that have been selected for baselines."*<br>**Justificación:** El equipo aprueba explícitamente la línea base de requisitos, mantiene trazabilidad bidireccional desde necesidades (`N-01` a `N-06`) hasta módulos e issues (`tipo:funcional` / `tipo:no-funcional`), y congela los ítems en la línea base de GitHub. |

---

## 3. Caracterización según CMMI (Áreas de Proceso: Desarrollo de Requerimientos — RD, Administración de Requerimientos — REQM y GG 2)

> **Propósito del área RD:** *"El propósito de Desarrollo de Requerimientos (RD) es producir y analizar los requerimientos del cliente, del producto y de las componentes del producto."*
> **Propósito del área REQM:** *"El propósito de Administración de Requerimientos (REQM) es administrar los requerimientos de los productos y componentes de producto del proyecto e identificar inconsistencias entre esos requerimientos y los planes y productos de trabajo del proyecto."*

### 3.1 Objetivos y prácticas específicas (RD y REQM)

| Área de proceso / objetivo / práctica | Decisión | Cita textual y justificación |
|---|---|---|
| **RD SG 2 Desarrollar los Requerimientos del Producto** | **Aplica** | **Cita textual:** *"Los requerimientos del cliente son refinados y elaborados para desarrollar los requerimientos del producto y de las componentes del producto."*<br>**Justificación:** Transforma las necesidades de usuarios con discapacidad visual, administradores e instituciones en especificaciones técnicas estructuradas. |
| **RD SP 2.1 Establecer Requerimientos del Producto y sus Componentes** | **Aplica** | **Cita textual:** *"Establecer y mantener requerimientos del producto y de las componentes de producto basados en los requerimientos del cliente."*<br>**Justificación:** Se materializa en los 38 RF y 16 RNF estructurados con criterios de aceptación verificables en GitHub Issues. |
| **RD SP 2.2 Asignar Requerimientos a las Componentes del Producto** | **Aplica parcialmente** | **Cita textual:** *"Asignar los requerimientos para cada componente de producto."*<br>**Justificación:** Se asignan lógicamente a los 7 módulos funcionales mediante issues padre (`tipo:modulo`), sin llegar aún al nivel de clases o paquetes detallados de arquitectura. |
| **RD SP 2.3 Identificar Requerimientos de Interfaz** | **Aplica** | **Cita textual:** *"Identificar los requerimientos de interfaz."*<br>**Justificación:** Se documentan en `[[02e-Requisitos-Interfaz]]` las interacciones externas con APIs de TTS/IA (Amazon Polly, OpenAI/Google/Anthropic), controlador `BRLTTY` y hardware Braille físico. |
| **RD SG 3 Analizar y Validar Requerimientos (SP 3.1 a SP 3.5)** | **Aplica parcialmente** | **Cita textual (SP 3.3 / SP 3.4):** *"SP 3.3 Analizar los requerimientos para asegurar que son necesarios y suficientes. SP 3.4 Analizar los requerimientos para equilibrar las necesidades de los interesados y las restricciones."*<br>**Justificación:** Se ejecuta análisis interno de suficiencia y detección de ambigüedades (`[RSG-14]`), omitiendo escenarios operacionales complejos (`SP 3.1`) y validación formal con clientes reales (`SP 3.5`) en esta etapa temprana. |
| **REQM SG 1 Administrar los Requerimientos (SP 1.1 a SP 1.5)** | **Aplica parcialmente** | **Cita textual (SP 1.3 / SP 1.4):** *"SP 1.3 Administrar los cambios a los requerimientos a medida que evolucionan durante el proyecto. SP 1.4 Mantener trazabilidad bidireccional entre los requerimientos y los productos de trabajo."*<br>**Justificación:** Se controla la trazabilidad desde `N-01..N-06` hasta módulos y pruebas, y se bloquean cambios sin justificación para prevenir `[RSG-11]` (*scope creep*). |

### 3.2 Objetivo y prácticas genéricas (GG 2 Institucionalizar un Proceso Administrado)

| Práctica genérica | Decisión | Cita textual y justificación |
|---|---|---|
| **GP 2.2 Planificar el proceso** | **Aplica** | **Cita textual:** *"Establecer y mantener el plan para realizar el proceso."*<br>**Justificación:** Define las reglas de redacción, estructura de issues y criterio de salida (línea base aprobada). |
| **GP 2.3 Proveer recursos** | **Aplica** | **Cita textual:** *"Proveer los recursos adecuados para realizar el proceso, desarrollar los productos de trabajo y proveer los servicios del proceso."*<br>**Justificación:** GitHub (Issues, Projects, Wiki), plantillas de requisitos y tiempo del equipo. |
| **GP 2.4 Asignar responsabilidades** | **Aplica** | **Cita textual:** *"Asignar responsabilidad y autoridad para realizar el proceso, desarrollar los productos de trabajo y proveer los servicios del proceso."*<br>**Justificación:** Cada módulo tiene un responsable de redacción y revisión cruzada. |
| **GP 2.6 Administrar la configuración** | **Aplica** | **Cita textual:** *"Colocar los productos de trabajo designados del proceso bajo niveles apropiados de control de configuración."*<br>**Justificación:** Historial de cambios en Issues y Wiki tras aprobar la línea base. |
| **GP 2.7 Identificar e involucrar a los interesados** | **Aplica** | **Cita textual:** *"Identificar e involucrar a los interesados relevantes según lo planificado."*<br>**Justificación:** Representación de usuarios con discapacidad visual, instituciones y administradores mediante el docente/monitor. |

*Prácticas genéricas no seleccionadas:* **GP 2.1**, **GP 2.5**, **GP 2.8**, **GP 2.9** y **GP 2.10** se omiten por corresponder a gobierno organizacional, capacitación formal, auditorías de calidad de proceso y revisiones gerenciales fuera del alcance académico.

---

## 4. Narrativa de implementación consolidada

*(Entre paréntesis se indica la cláusula normativa respaldada en cada decisión).*

### 4.1 Preparación y delimitación funcional

Para evitar ambigüedades desde el inicio de la ruta crítica, el equipo estableció el proceso de Definición de Requisitos como un proceso administrado (**GG 2**), fijando el flujo de trabajo en GitHub y como criterio de salida una línea base aprobada por los cinco integrantes (**GP 2.2**). Se habilitaron la Wiki, los formularios de Issues y la vista *Registro de Requisitos* del Project (**ISO 6.4.3.3 a.3, a.4** y **GP 2.3**), asignando módulos específicos a cada integrante (**GP 2.4**).

Aplicando **ISO 6.4.3.3 a.1 y a.2**, Daniel y el equipo delimitaron la frontera funcional de **ScreenReader**: el sistema procesará documentos PDF, Word y HTML mediante síntesis de voz, comandos de voz, contextualización previa por IA y salida táctil Braille, dejando explícitamente fuera de alcance la edición de archivos fuente y el diseño de hardware.

### 4.2 Especificación de requisitos técnicos, calidad e interfaces

Tomando las necesidades aprobadas (`N-01` a `N-06`), el equipo ejecutó **ISO 6.4.3.3 b (b.1–b.4)** y **CMMI RD SP 2.1**. Cada capacidad se desglosó en requisitos funcionales atómicos (38 RF) asociados a sus 7 módulos padre (`tipo:modulo`), cumpliendo **RD SP 2.2**. Paralelamente, se definieron las restricciones tecnológicas (Python 3.x, `BRLTTY`, `louis`, WCAG 2.1 AA) y los 16 requisitos no funcionales vinculados a los atributos críticos de calidad (`b.3`): tiempo de carga e inicio de lectura $\le 2\text{ s}$, contextualización por IA $< 3\text{ s}$ sin bloqueo, latencia Braille $\le 2\text{ s}$, disponibilidad del $99,5\%$, puntaje SUS $> 68$ y encriptación de documentos temporales. Asimismo, mediante **RD SP 2.3**, se especificaron las interfaces externas con las APIs de TTS/PLN y los dispositivos físicos Braille en `[[02e-Requisitos-Interfaz]]`.

### 4.3 Análisis de consistencia, resolución de ambigüedades y línea base

Antes de congelar la especificación, el equipo aplicó **ISO 6.4.3.3 c (c.1–c.2)** y **CMMI RD SP 3.3–SP 3.4**, revisando de forma cruzada todos los issues para verificar suficiencia y detectar contradicciones. Durante esta revisión se descubrió la inconsistencia entre el umbral de inicio de lectura de $< 3\text{ s}$ y el tiempo máximo de respuesta de $\le 2\text{ s}$ (registrada y tratada como riesgo crítico `[RSG-14]`), fijando criterios de medición exactos por tipo de operación para eliminar la ambigüedad.

Finalmente, con apoyo de la revisión del docente/monitor como representante de los interesados (**ISO 6.4.3.3 c.3** y **GP 2.7**), el equipo aprobó formalmente el conjunto de 38 RF y 16 RNF (**ISO 6.4.3.3 d.1, d.3**). Desde ese momento, cada requisito quedó trazado desde su necesidad de origen hasta su módulo e iteración (**d.2** y **REQM SP 1.4**), bajo control de configuración en GitHub (**GP 2.6** y **REQM SP 1.3**), asegurando que cualquier solicitud posterior de cambio pase por evaluación de impacto para evitar *scope creep* (`[RSG-11]`).

<!-- Revisado  ✅ -->  