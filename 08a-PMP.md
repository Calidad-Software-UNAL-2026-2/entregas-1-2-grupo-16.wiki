# Paso 8.2 — Plan de Gestión del Proyecto (PMP)

> **Esta página es, junto con el contrato, el artefacto de mayor peso en la calificación de la entrega** (ver rúbrica, Componente A — 1.3, y Componente B — 1.4). No se acepta como PMP una lista de enlaces a otras páginas de la wiki. El PMP es un documento propio, redactado, que demuestra dominio integral del proyecto.

## Qué deben hacer, exactamente

1. **Consultar directamente la norma ISO/IEC/IEEE 16326:2009** (o la estructura equivalente vista en clase) e identificar cuáles son sus secciones/apartados. Esto lo hace el equipo — no está resuelto en esta plantilla ni en ninguna otra página del repositorio.
2. Por cada sección de la norma, **identificar qué parte del trabajo ya desarrollado en los Pasos 1 a 7 la cubre**. Es normal que una sola sección de la norma se cubra con información repartida en varias páginas de wiki, varios Issues o una vista del Project — el trabajo de este paso es precisamente hacer esa síntesis.
3. **Redactar, para cada sección de la norma, un resumen narrativo propio** (no copiar/pegar el contenido literal de otras páginas) que explique cómo el proyecto la satisface, y enlazar a la wiki/Issue/Project correspondiente **solo como referencia para quien quiera profundizar en el detalle completo**.
4. Si alguna sección de la norma **no tiene contenido del proyecto que la cubra** (P.D. Son varias), declárenlo explícitamente como una brecha (no la omitan ni la oculten).

# Paso 8.2 — Plan de Gestión del Proyecto (PMP)

**Estándar de referencia:** ISO/IEC/IEEE 16326:2009 (*Systems and software engineering — Life cycle processes — Project management*)  
**Proyecto:** ScreenReader — Sistema de Lectura Accesible, Contextualización por IA y Soporte Braille  
**Equipo ejecutor:** Santiago Castro Herrera, Samuel [Apellido], Daniel [Apellido], Santiago [Apellido 2], Juan José [Apellido]

---

## 1. Propósito y enfoque normativo del PMP

El presente Plan de Gestión del Proyecto (PMP) consolida de manera integral la planificación técnica, administrativa, financiera y de calidad del proyecto **ScreenReader**, estructurado bajo los apartados normativos de la **ISO/IEC/IEEE 16326:2009** (cláusula 5.4 / estructura estándar del *Project Management Plan*). El documento sintetiza las decisiones tomadas a lo largo de los Pasos 1 a 7, referencia los artefactos detallados en el repositorio de GitHub y declara explícitamente las brechas normativas derivadas de su contexto académico de 6 meses.

---

## 2. Desarrollo de las Secciones según ISO/IEC/IEEE 16326:2009

### 2.1 Sección 1: Visión General del Proyecto (*Project Overview*)

#### 1.1 Propósito, alcance y objetivos del proyecto
**ScreenReader** es una aplicación multiplataforma (PC, smartphone y tableta) desarrollada en Python 3.x cuyo propósito es eliminar las barreras de acceso a la información digital para personas con discapacidad visual y sordoceguera. El sistema permite cargar y procesar documentos (PDF, Word, HTML) y páginas web, generar una contextualización previa mediante Inteligencia Artificial/PLN, narrar los contenidos en tiempo real mediante síntesis de voz natural (TTS), operar mediante comandos de voz y sincronizar la lectura táctil y navegación física con dispositivos de línea Braille.

Los objetivos del proyecto se rigen por tres metas medibles:
1. **Rendimiento:** Inicio de lectura vocal y sincronización táctil Braille en $\le 2\text{ segundos}$ en el $99,5\%$ de los casos, y generación de contextualización previa por IA en $< 3\text{ segundos}$ sin bloqueo de interfaz.
2. **Confiabilidad:** Disponibilidad operativa del $99,5\%$ y $0\%$ de cierres inesperados ante desconexiones de periféricos o archivos corruptos, preservando siempre la posición exacta de lectura.
3. **Usabilidad e inclusión:** Puntaje superior a $68$ en la escala *System Usability Scale* (SUS), satisfacción de usuario superior al $85\%$ y cumplimiento íntegro de **WCAG 2.1 Nivel AA**.

Quedan explícitamente fuera de alcance la edición o modificación de documentos fuente, la conversión táctil de gráficos 3D complejos, la fabricación de hardware Braille propietario, las pasarelas de pago comerciales y el soporte operativo posterior a los 6 meses del proyecto.
* **Referencias detalladas:** `[[01-Extension-Modelo-Verbal]]`, `[[02c-Necesidades-Negocio]]`, `[[04b-Declaracion-Alcance]]`.

#### 1.2 Supuestos y restricciones
El plan opera bajo cuatro restricciones principales: (i) horizonte estricto de ejecución de **6 meses** con un equipo de **5 integrantes** (jornada de 160 h/mes por integrante); (ii) gestión obligatoria en el ecosistema GitHub (Wiki, Issues, Projects y Actions); (iii) arquitectura modular en Python 3.x integrando librerías de extracción (`pypdf`, `pdfplumber`, `python-docx`, `BeautifulSoup`), PLN/TTS (`spaCy`, Amazon Polly / APIs LLM, Vosk) y hardware Braille (`louis`, `BRLTTY`); y (iv) cumplimiento de ISO/IEC/IEEE 29148, ISO/IEC/IEEE 12207:2017 y WCAG 2.1 AA. Se asume la disponibilidad de líneas Braille comerciales para pruebas de integración y la colaboración de una institución educativa aliada para las sesiones de validación con 5 usuarios reales.
* **Referencias detalladas:** `[[02e-Requisitos-Interfaz]]`, `[[04b-Declaracion-Alcance]]` (Sección 2).

#### 1.3 Entregables del proyecto
El proyecto produce dos grandes familias de entregables: (a) **Entregables de gestión e ingeniería**, consolidados en el repositorio GitHub (especificación de requisitos con 38 RF y 16 RNF, mapa de procesos, declaración de alcance y EDT, registro de 16 riesgos, estimaciones FPA/Planning Poker, cronograma PERT/Gantt, presupuesto con Curva S, caracterizaciones normativas, este PMP y el contrato); y (b) **Entregables de producto software**, compuestos por los 7 módulos funcionales integrados, la suite de pruebas verificadas y los manuales accesibles de usuario y administrador.
* **Referencias detalladas:** `[[04b-Declaracion-Alcance]]` (Sección 6: Índice de Entregables).

#### 1.4 Evolución del PMP
Este PMP constituye la línea base inicial aprobada por los cinco integrantes al cierre de la fase de planificación. Cualquier actualización derivada de cambios aprobados en alcance, cronograma o materialización de riesgos críticos deberá registrarse mediante control de configuración en el historial de la Wiki y en los Issues correspondientes, previa aprobación unánime del equipo y revisión con el comité evaluador (docente/monitor).

---

### 2.2 Sección 2: Referencias (*References*)

El proyecto se sustenta en los siguientes estándares, marcos metodológicos y documentos internos:
* **ISO/IEC/IEEE 12207:2017:** *Systems and software engineering — Software life cycle processes* (procesos de requisitos, planificación, gestión de riesgos, validación y mapa de procesos).
* **ISO/IEC/IEEE 16326:2009:** *Systems and software engineering — Life cycle processes — Project management* (estructura rectora de este PMP).
* **ISO/IEC/IEEE 29148:2018:** Especificación de requisitos de ingeniería de sistemas y software.
* **CMMI-DEV v1.3:** *Capability Maturity Model Integration* (objetivo genérico GG 2 y áreas de proceso RD, REQM, PP, RSKM y VAL).
* **BABOK v3:** *Business Analysis Body of Knowledge* (elicitación, clasificación de necesidades y análisis de interesados).
* **WCAG 2.1 Nivel AA:** Pautas de accesibilidad para el contenido web y aplicaciones asistivas.
* **Documentos base del proyecto:** `[[02a-Tailoring-Normativo-Requisitos]]` a `[[07e-Proceso-Validacion]]` en la Wiki y vistas de GitHub Projects.

---

### 2.3 Sección 3: Organización del Proyecto (*Project Organization*)

#### 3.1 Estructura organizacional, roles y responsabilidades
El equipo está conformado por cinco profesionales con responsabilidades técnicas y de gestión claramente delimitadas (CMMI GP 2.4):
* **Santiago Castro Herrera (Gerente de Proyecto y Calidad/Accesibilidad):** Coordina la planificación global, lidera el proceso de Gestión de Riesgos, supervisa el cumplimiento de WCAG 2.1 AA y la evaluación SUS.
* **Samuel [Apellido] (Líder de Estimación, Métricas y Presupuesto):** Responsable de la estimación de esfuerzo (FPA y Planning Poker), estructuración del cronograma PERT/Ruta Crítica, presupuesto y seguimiento de la Curva S.
* **Daniel [Apellido] (Líder de Ingeniería de Requisitos y Análisis de Negocio):** Coordina la elicitación, trazabilidad y control de cambios de los 38 RF y 16 RNF, así como el diseño de interfaces de usuario accesibles.
* **Santiago [Apellido 2] (Arquitecto de Software e Integración Braille/PLN):** Diseña la arquitectura modular en Python y lidera la integración con `BRLTTY`, `louis` y los servicios de IA/PLN.
* **Juan José [Apellido] (Líder de Verificación, Validación y Pruebas):** Dirige las pruebas unitarias, de estrés y las sesiones de validación en campo con usuarios finales con discapacidad visual.

#### 3.2 Interesados externos e interfaces organizacionales
Se identifican cuatro grupos de interesados externos clave: (i) **Usuarios finales con discapacidad visual y sordoceguera**; (ii) **Administradores del sistema**; (iii) **Instituciones educativas, bibliotecas y ONG**; y (iv) **El Comité Evaluador / Cliente académico** (docente y monitor del curso, quienes actúan como contraparte contractual y aclaran dudas funcionales).
* **Referencias detalladas:** `[[02b-Actores]]`, `[[02d-Necesidades-Interesados]]`.

---

### 2.4 Sección 4: Procesos de Gestión y Técnicos (*Management and Technical Processes*)

#### 4.1 Modelo de ciclo de vida y mapa de procesos
De los 30 procesos de la ISO/IEC/IEEE 12207:2017, el equipo seleccionó y adaptó (*tailoring*) **19 procesos** (5 estratégicos, 4 de apoyo y 10 clave/misionales) y excluyó 11 procesos corporativos multiproyecto. Para ejecutar los procesos clave se adoptó un **Modelo de Ciclo de Vida Iterativo** estructurado en tres iteraciones incrementales:
* **Iteración 1 (Núcleo de lectura vocal):** Carga de documentos (PDF, Word, HTML) y narración TTS en tiempo real.
* **Iteración 2 (Hardware Braille y navegación):** Integración bidireccional USB/Bluetooth con líneas Braille (`louis` + `BRLTTY`), lectura silenciosa y controles físicos.
* **Iteración 3 (IA y actualizaciones):** Contextualización previa automática con PLN/IA y actualización silenciosa en segundo plano.
* **Referencias detalladas:** `[[03a-Mapa-Procesos-Caracterizacion]]`, `docs/mapa-procesos.md`, `[[04c-Modelo-Ciclo-Vida]]`.

#### 4.2 Gestión de requisitos, configuración y calidad
Los requisitos se gestionan bajo línea base congelada en GitHub Issues con trazabilidad bidireccional desde las necesidades `N-01` a `N-06`. El control de configuración (GP 2.6) se apoya en el historial de versiones de Git, ramas por funcionalidad, Pull Requests y etiquetas de línea base en la Wiki. La calidad se asegura mediante revisiones cruzadas entre pares, pruebas automatizadas de latencia/estrés y evaluación de usabilidad con el instrumento SUS.
* **Referencias detalladas:** `[[07c-Proceso-Definicion-Requisitos]]`, `[[07e-Proceso-Validacion]]`.

#### 4.3 Gestión de riesgos
Se implementa un proceso continuo de gestión de riesgos con 5 categorías (`TEC`, `CAL`, `SEG`, `EXT`, `GES`) y matriz cualitativa $P \times I$ (1 a 5). De los **16 riesgos identificados**, **5 son críticos** (`[RSG-01]`, `[RSG-03]`, `[RSG-07]`, `[RSG-12]`, `[RSG-14]`), **8 altos** y **3 moderados**. Cada riesgo crítico/alto dispone de un plan preventivo, un plan de contingencia activable por disparador y un responsable asignado.
* **Referencias detalladas:** `[[05a-Intro-Gestion-Riesgos]]`, `[[07d-Proceso-Gestion-Riesgos]]`, GitHub Project (*Registro de Riesgos*).

---

### 2.5 Sección 5: Planes de Trabajo, Cronograma y Presupuesto (*Work Packages, Schedule, and Budget*)

#### 5.1 Estructura de Desglose del Trabajo (EDT) y estimación de esfuerzo
La EDT descompone el proyecto en paquetes de trabajo manejables organizados por entregables de gestión e iteraciones técnicas. La estimación de esfuerzo se trianguló mediante dos métodos independientes: **Análisis de Puntos de Función (FPA)**, que arrojó una duración estimada de **4,7 meses** (asumiendo $15\text{ h/PF}$ y $160\text{ h/mes}$ por integrante), y **Planning Poker** sobre las historias de usuario con sprints de 2 semanas, que estimó **4,9 meses**. Ambos resultados confirman la viabilidad del proyecto dentro de la restricción contractual de **6 meses**, dejando una holgura de gestión de $\sim 1,1\text{ meses}$.
* **Referencias detalladas:** `[[04b-Declaracion-Alcance]]` (Sección 5), `[[06a-Intro-Estimacion]]`.

#### 5.2 Cronograma, ruta crítica e hitos
Mediante estimación PERT (tiempos optimista, más probable y pesimista) se programaron las actividades del proyecto en la vista *Roadmap* de GitHub Projects. La **ruta crítica** atraviesa secuencialmente la aprobación de la línea base de requisitos, el diseño de arquitectura modular, el desarrollo de las tres iteraciones técnicas (énfasis en OCR/TTS, integración Braille y motor IA), las pruebas de estrés de rendimiento y la validación final con usuarios con discapacidad visual.
* **Referencias detalladas:** GitHub Project (*vista Roadmap*), Issues `[ACT-XX]`.

#### 5.3 Presupuesto y Curva S
El presupuesto consolidado del proyecto asciende a **$98.793.403,0 COP**, distribuido a lo largo de 5 meses de ejecución efectiva según la **Curva S** acumulada:
* **Línea Base de Costos (Talento humano, infraestructura tecnológica, licencias/APIs y apoyo a pruebas):** **$76.732.000,0 COP**.
* **Reserva de Contingencia (calculada sobre la exposición de los riesgos críticos `RSG-01`, `RSG-03`, `RSG-07` y `RSG-12` a razón de 1 SMMLV = $1.750.905 COP por punto de impacto):** **$22.061.403,0 COP**.
* **Referencias detalladas:** `[[06b-Presupuesto-Curva-S]]`.

---

### 2.6 Sección 6: Planes de Apoyo (*Supporting Processes Plans*)

* **Infraestructura y sistemas habilitantes:** Entornos de desarrollo Python 3.x, repositorio GitHub, servicios cloud para APIs de NLP/TTS (Amazon Polly, OpenAI/Google/Anthropic) y hardware físico de prueba (PC, smartphones Android/iOS y líneas Braille USB/Bluetooth con controlador `BRLTTY`).
* **Medición y métricas:** Recolección cuantitativa de tiempos de respuesta (carga/Braille $\le 2\text{ s}$, IA $< 3\text{ s}$), porcentaje de disponibilidad ($99,5\%$), tasa de fallos y puntajes SUS ($> 68$) y satisfacción ($> 85\%$).
* **Referencias detalladas:** `[[03a-Mapa-Procesos-Caracterizacion]]` (Sección 3.2: Procesos de Apoyo).

---

## 3. Declaración Explícita de Brechas Normativas (ISO/IEC/IEEE 16326:2009 y CMMI)

En cumplimiento del principio de rigor normativo y transparencia del *tailoring*, se declaran las siguientes secciones y prácticas de las normas de referencia que **no están cubiertas** en este proyecto y su justificación:

| Apartado / Cláusula no cubierta | Norma | Justificación de la brecha |
|---|---|---|
| **Plan de Adquisiciones y Gestión de Proveedores** (*Acquisition / Supplier Management*) | ISO 16326:2009 / ISO 12207 (6.1) | El equipo desarrolla directamente todo el software y consume APIs/librerías bajo licencias estándar sin procesos formales de licitación ni subcontratación. |
| **Plan de Capacitación y Desarrollo de Personal** (*Training Plan* / GP 2.5 institucional) | ISO 16326:2009 / CMMI GG 2 | No existe un programa corporativo de entrenamiento formal; las brechas puntuales de conocimiento (Curva S, GitHub Projects) se resuelven mediante autoaprendizaje puntual del equipo. |
| **Plan de Operación Prolongada y Retiro del Sistema** (*Transition to Operations & Disposal*) | ISO 16326:2009 / ISO 12207 (6.4.12–6.4.13) | El horizonte del contrato cubre únicamente los 6 meses de desarrollo, validación y entrega piloto; la operación multianual y el retiro definitivo quedan fuera de alcance. |
| **Gobierno Corporativo, Gestión de Portafolio y Nivel de Madurez 3** (*GG 3: GP 3.1 y GP 3.2*) | ISO 12207 (6.2) / CMMI Nivel 3 | Al tratarse de una ejecución académica única, no existen procesos estándar organizacionales ni activos históricos corporativos de mejora continua; el equipo opera bajo **CMMI Nivel 2 (GG 2: Proceso Administrado)**. |
| **Monitoreo Cuantitativo de Valor Ganado (EVM) en Ejecución** | ISO 16326:2009 / CMMI PMC | El proyecto se entrega en fase de planificación y diseño detallado; se define la línea base de la Curva S, pero no se registran costos reales (*Actual Cost*) ni valor ganado (*Earned Value*) de ejecución posterior. |


## Advertencia

Al realizar el PMP tengan en cuenta el criterio "Rigor normativo" de la matriz de niveles (1.4) de la rúbrica — Pueden llegar a obtener un **Insuficiente** en ese ítem sin importar qué tan completo esté el resto del proyecto.
