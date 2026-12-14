# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-*.yml`), que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales** — es decir, los procesos técnicos del ciclo de vida del software (p. ej. Requisitos, Diseño, Implementación, Testing). Los procesos estratégicos y de apoyo **no se representan ahí**: se caracterizan únicamente en esta página.

En resumen:

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos



De los procesos del ciclo de vida de la **ISO/IEC/IEEE 12207:2017**, seleccione los pertinentes al alcance del proyecto, clasificándolos en las tres categorías anteriores, y justifique brevemente por qué se incluye cada uno (*tailoring*). No es necesario citar textualmente ninguna cláusula en este paso — eso solo aplica al Paso 7.

## 3. Molde de caracterización (copiar y pegar por cada proceso)

Use este bloque una vez por cada proceso seleccionado, sin importar su tipo:

```
### Proceso: <Nombre del proceso>

- **Tipo:** Estratégico / De apoyo / Clave
- **Justificación de la selección:** <por qué se incluye este proceso en el tailoring del proyecto>
- **Entradas:** <...>
- **Actividades:** <...>
- **Salidas:** <...>
- **Recursos:** <...>
```

## 3.1 Procesos estratégicos

### 1. Procesos Estratégicos

#### **Proceso: Análisis de Negocio**

- **Justificación de la selección:** Se incluye porque fundamenta el propósito estratégico de **Screen Reader** al delimitar la brecha de acceso a la información y educación de las personas con discapacidad visual y sordoceguera, además de definir el rol de instituciones educativas, bibliotecas y ONG en la adopción de la solución.
- **Entradas:** Problemática de barreras de acceso a textos impresos y digitales; contexto de instituciones educativas, bibliotecas y ONG; análisis de soluciones existentes en el mercado.
- **Actividades:** Analizar las barreras tecnológicas de acceso a la información; definir las necesidades de negocio (mitigación de barreras, infraestructura inclusiva para entidades y optimización de la interacción digital); establecer la viabilidad y el alcance estratégico del proyecto a seis meses.
- **Salidas:** Documento de Visión y Alcance; catálogo de necesidades de negocio (`02c-Necesidades-Negocio`); objetivos estratégicos y métricas meta (satisfacción > 85%, SUS > 68).
- **Recursos:** Investigación de mercado y referente comparativo (JAWS, NVDA), contexto institucional, analista de negocio.

#### **Proceso: Planificación del Proyecto**

- **Justificación de la selección:** Es indispensable para estructurar y coordinar el horizonte de seis meses del proyecto, organizando las iteraciones, hitos, asignación de roles y estimación de esfuerzo de los 7 módulos funcionales y los atributos de calidad exigidos.
- **Entradas:** Alcance del proyecto; necesidades de negocio; horizonte temporal de 6 meses; restricciones técnicas y equipo disponible.
- **Actividades:** Definir el cronograma maestro por iteraciones; descomponer entregables y dependencias; asignar responsabilidades por rol (análisis, arquitectura, UX accesible, desarrollo Python, QA y despliegue); planificar hitos de validación con usuarios reales e instituciones aliadas.
- **Salidas:** Plan de Proyecto; cronograma maestro e hitos; matriz de roles y responsabilidades; plan de iteraciones.
- **Recursos:** **GitHub Projects**, herramientas de planificación (diagramas Gantt/tableros), líder de proyecto y equipo técnico.

#### **Proceso: Evaluación y Control del Proyecto**

- **Justificación de la selección:** Permite supervisar periódicamente el avance real frente al plan de seis meses, detectar desviaciones técnicas o de cronograma y aplicar acciones correctivas oportunas sin comprometer la fecha de entrega ni la calidad del producto.
- **Entradas:** Plan de Proyecto; estado de issues e hitos en **GitHub Projects**; informes de avance, reportes de pruebas y métricas recolectadas.
- **Actividades:** Monitorear el progreso de las iteraciones y el cierre de requisitos; comparar el desempeño real frente al cronograma y presupuesto; gestionar cambios de alcance; definir y dar seguimiento a acciones correctivas.
- **Salidas:** Informes periódicos de estado del proyecto; registro de acciones correctivas y ajustes aprobados al plan.
- **Recursos:** Tableros de seguimiento (**GitHub Projects**), actas de revisión periódica, líder de proyecto.

#### **Proceso: Gestión de Riesgos**

- **Justificación de la selección:** Es crítico para anticipar y mitigar riesgos técnicos y operativos propios de **Screen Reader**, como la latencia en el procesamiento de lenguaje natural (NLP) para la contextualización IA (< 3 s), incompatibilidades multiplataforma, fallos en la sincronización con hardware Braille (`BRLTTY`) o errores al parsear documentos PDF/Word/HTML complejos.
- **Entradas:** Especificación de requisitos; arquitectura propuesta; dependencias externas (APIs de NLP/TTS y dispositivos físicos Braille); contexto del cronograma.
- **Actividades:** Identificar riesgos técnicos, de accesibilidad, seguridad y calendario; analizar probabilidad e impacto; definir estrategias de mitigación y contingencia (por ejemplo, omisión inmediata de contextualización IA o manejo limpio de desconexiones Braille); monitorear riesgos continuamente.
- **Salidas:** Matriz de riesgos actualizada; planes de mitigación y contingencia; registro de incidentes activados.
- **Recursos:** Equipo técnico y de arquitectura, herramientas de seguimiento de riesgos, historial de incidencias.

#### **Proceso: Gestión de la Calidad**

- **Justificación de la selección:** Establece desde el nivel organizacional las políticas, normas y umbrales de calidad no negociables que gobiernan el proyecto: puntaje SUS > 68, satisfacción de usuario > 85%, tiempos de respuesta <= 2 s, disponibilidad del 99.5% y estándares de encriptación y accesibilidad.
- **Entradas:** Objetivos estratégicos del proyecto; requisitos no funcionales; normativa de accesibilidad digital (**WCAG**) y seguridad de la información.
- **Actividades:** Definir la política y los estándares de calidad, codificación, accesibilidad y encriptación; establecer los criterios de aceptación transversales; fijar el marco metodológico para pruebas funcionales, de estrés y de usabilidad con personas con discapacidad visual.
- **Salidas:** Plan de Gestión de la Calidad; estándares de accesibilidad, codificación y seguridad adoptados para el proyecto.
- **Recursos:** Pautas **WCAG**, instrumento **System Usability Scale (SUS)**, estándares de encriptación, líder de calidad.

---

## 3.2 Procesos de apoyo

### 2. Procesos De Apoyo

#### **Proceso: Gestión de la Infraestructura**

- **Justificación de la selección:** Se incluye porque el proyecto requiere aprovisionar y mantener entornos heterogéneos de desarrollo, pruebas y despliegue que abarcan smartphones, tabletas, PC, servicios en la nube para APIs de IA/TTS y periféricos físicos de línea Braille.
- **Entradas:** Requisitos técnicos y de interfaz del proyecto; matriz de plataformas objetivo (Android, iOS, escritorio) y modelos de pantallas Braille compatibles.
- **Actividades:** Aprovisionar y configurar entornos de desarrollo, integración y pruebas; instalar librerías Python (`pypdf`, `pdfplumber`, `python-docx`, `BeautifulSoup`, `louis`), controlador `BRLTTY` y credenciales de APIs (NLP/TTS); mantener disponibles los servidores y dispositivos físicos de prueba.
- **Salidas:** Entornos de desarrollo, pruebas y despliegue operativos; inventario de hardware Braille y configuración de infraestructura.
- **Recursos:** Equipos PC, smartphones y tabletas de prueba, líneas Braille físicas, servicios en la nube, administrador de infraestructura.

#### **Proceso: Gestión de la Configuración**

- **Justificación de la selección:** Es esencial para controlar de manera estricta las versiones del código Python, la documentación técnica y de requisitos, los modelos/prompts de IA y el historial de versiones exigido para las actualizaciones sin interrupción del servicio.
- **Entradas:** Código fuente en Python, documentación en Wiki, especificaciones de requisitos, diseños UX/UI, archivos de configuración y workflows CI/CD.
- **Actividades:** Administrar repositorios, ramas, pull requests y etiquetas de versión; controlar solicitudes de cambio sobre requisitos y diseño; establecer líneas base aprobadas al cierre de cada iteración y liberar paquetes versionados para despliegue.
- **Salidas:** Repositorio GitHub versionado con trazabilidad completa; líneas base aprobadas; historial oficial de versiones y cambios.
- **Recursos:** Git, GitHub (repositorio, Wiki, Actions), convenciones de commits y branching, responsable de configuración.

#### **Proceso: Medición**

- **Justificación de la selección:** Resulta imprescindible para recolectar y analizar evidencia cuantitativa que demuestre el cumplimiento real de los atributos de calidad exigidos: tiempo de carga y sincronización Braille <= 2 s, contextualización IA < 3 s, disponibilidad del 99.5%, tasa de errores, puntaje SUS > 68 e índice de satisfacción > 85%.
- **Entradas:** Requisitos no funcionales cuantificables; registros de ejecución y telemetría del sistema; resultados de pruebas de estrés y encuestas de usuario.
- **Actividades:** Definir indicadores y mecanismos de recolección de métricas; instrumentar tiempos de respuesta de carga, TTS, IA y transmisión Braille; monitorear disponibilidad y tasas de fallo; consolidar resultados del cuestionario SUS y satisfacción para la toma de decisiones.
- **Salidas:** Reportes periódicos de métricas de desempeño y calidad; tablero de indicadores de cumplimiento de SLA y usabilidad.
- **Recursos:** Herramientas de monitoreo (APM/logs), scripts de benchmark, herramientas de pruebas de carga, formularios accesibles SUS, analista de QA.

#### **Proceso: Aseguramiento de la Calidad**

- **Justificación de la selección:** Garantiza de manera continua e independiente que los procesos ejecutados y los artefactos producidos en cada fase cumplan efectivamente con el Plan de Gestión de la Calidad, las normas de encriptación y los estándares de accesibilidad, evitando defectos tardíos.
- **Entradas:** Plan de Gestión de la Calidad; entregables de cada proceso (requisitos, arquitectura, código, manuales); reportes de verificación y validación.
- **Actividades:** Realizar revisiones por pares y auditorías de procesos y entregables; ejecutar análisis estático de código y chequeos de seguridad; verificar adherencia a pautas **WCAG** y criterios de trazabilidad; registrar no conformidades y verificar su cierre.
- **Salidas:** Informes de auditoría y revisión de calidad; registro de no conformidades y evidencia de acciones correctivas cerradas.
- **Recursos:** Listas de verificación (checklists) de calidad y accesibilidad, herramientas de análisis estático (linters/seguridad), analista de QA.

---

## 3.3 Procesos clave / misionales

> Recuerde: estos procesos, además de caracterizarse aquí, deben quedar representados en `docs/mapa-procesos.md` mediante el workflow de GitHub Actions correspondiente (flujo único o paralelo, según el modelo de ciclo de vida) — ver el `README.md` del repositorio.

### 3 Procesos Clave / Misionales

#### **Proceso: Definición de Necesidades y Requisitos de los Interesados**

- **Justificación de la selección:** Se incluye porque el éxito de una tecnología asistiva depende de capturar fielmente las necesidades reales de autonomía, privacidad y navegación de los usuarios con discapacidad visual y sordoceguera, así como las demandas operativas del administrador y las instituciones aliadas.
- **Entradas:** Modelo verbal extendido (compatibilidad con líneas Braille y generación automática de contextualización previa); necesidades de negocio (mitigación de barreras de acceso, infraestructura inclusiva para entidades y optimización de la interacción digital); perfiles de actores (usuarios con discapacidad visual y sordoceguera, administrador del sistema, ONG, educadores, bibliotecas y desarrolladores).
- **Actividades:** Elicitar expectativas de autonomía, privacidad y navegación multiplataforma (smartphones, tabletas y PC); identificar necesidades de administración de cuentas, verificación de accesibilidad documental, soporte técnico y canales de retroalimentación con instituciones aliadas; priorizar necesidades por actor.
- **Salidas:** Catálogo de actores y necesidades de los interesados (`02b-Actores`, `02c-Necesidades-Negocio`, `02d-Necesidades-Interesados`); escenarios de uso para lectura auditiva y táctil.
- **Recursos:** Marco **BABOK v3**, usuarios con discapacidad visual, representantes de ONG, educadores, bibliotecas y analistas de negocio.

#### **Proceso: Definición de Requisitos del Sistema/Software**

- **Justificación de la selección:** Traduce las necesidades de los interesados en especificaciones técnicas atómicas, no ambiguas y verificables para los 7 módulos del sistema, sus atributos de calidad cuantificables y sus interfaces externas, asegurando trazabilidad completa durante el desarrollo y las pruebas.
- **Entradas:** Catálogo de necesidades de los interesados; restricciones tecnológicas (multiplataforma, hardware Braille, APIs de IA) y umbrales de calidad del proyecto.
- **Actividades:** Desglosar requisitos funcionales atómicos y verificables en los 7 módulos del sistema (Carga de documentos PDF/Word/HTML, Lectura en tiempo real, Controles de navegación, Gestión de usuarios, Actualización del sistema, Compatibilidad con líneas Braille y Generación automática de contextualización); especificar requisitos no funcionales (rendimiento <= 2 s en carga/Braille y < 3 s en IA, disponibilidad 99.5%, SUS > 68, encriptación y autenticación) y requisitos de interfaz externa; validar trazabilidad y criterios de aceptación.
- **Salidas:** Especificación de Requisitos de Software (SRS) gestionada en **GitHub Issues** (módulos padre y sub-issues RF/RNF) y Wiki (`02e-Requisitos-Interfaz`); matriz de trazabilidad.
- **Recursos:** Estándares **BABOK v3** e **IEEE 29148**, **GitHub Issues** y **Projects** (vista Registro de Requisitos), analistas de requisitos.

#### **Proceso: Definición de la Arquitectura**

- **Justificación de la selección:** Es necesario para diseñar una estructura modular, escalable y segura que soporte múltiples sistemas operativos y acople sin fricciones la extracción de documentos en Python, los motores de NLP y TTS, el controlador de hardware Braille y el despliegue de actualizaciones en segundo plano.
- **Entradas:** Especificación de Requisitos de Software (RF, RNF y requisitos de interfaz); requisitos de escalabilidad modular, disponibilidad (99.5%) y seguridad.
- **Actividades:** Diseñar una arquitectura modular y escalable multiplataforma (smartphones, tabletas y PC); definir la integración del stack en Python (`pypdf`/`pdfplumber`, `python-docx`, `BeautifulSoup`), servicios de NLP (`spaCy`, `Hugging Face` o APIs como OpenAI, Google AI Studio y Anthropic), motores TTS (Amazon Polly / OpenAI Audio) y la capa de traducción/control Braille (`Liblouis`/`louis` y controlador `BRLTTY` vía USB/Bluetooth); especificar políticas de encriptación en almacenamiento temporal y tránsito, así como el despliegue de actualizaciones en segundo plano.
- **Salidas:** Documento de Arquitectura de Software; diagramas de componentes, despliegue e interfaces externas; decisiones arquitectónicas justificadas.
- **Recursos:** Herramientas de modelado (UML/C4), documentación técnica de APIs (NLP/TTS) y `BRLTTY`, arquitecto de software.

#### **Proceso: Definición del Diseño**

- **Justificación de la selección:** Se incluye para detallar la experiencia accesible (interfaz intuitiva, botones accesibles, comandos de voz, audios pregrabados diferenciados y navegación por hardware Braille) y la estructura interna de cada módulo antes de pasar a la codificación.
- **Entradas:** Documento de Arquitectura de Software; requisitos de usabilidad y accesibilidad (SUS > 68, navegación intuitiva y retroalimentación audible diferenciada).
- **Actividades:** Diseñar la interfaz gráfica accesible y los botones de navegación para smartphones, tabletas y PC; especificar flujos de interacción por comandos de voz, navegación secuencial de archivos y pulsaciones físicas de líneas Braille; definir el catálogo de audios pregrabados para eventos críticos (carga, errores, hipervínculos, conexión/desconexión Braille) con tono o efecto distinguible del texto narrado; diseñar el panel administrativo (usuarios, accesibilidad documental, soporte, feedback e historial de versiones) y el mecanismo de persistencia de posición exacta de lectura.
- **Salidas:** Prototipos de interfaz accesible; especificación de diseño detallado de módulos, estructuras de datos, flujos de voz y manejo limpio de errores sin cierre forzado.
- **Recursos:** Herramientas UX/UI (Figma), pautas de accesibilidad (**WCAG**), diseñadores UX/UI y arquitectos de software.

#### **Proceso: Implementación**

- **Justificación de la selección:** Corresponde a la construcción directa de los componentes de software de **Screen Reader** en Python, materializando tanto la lógica funcional de los 7 módulos como los controles de seguridad, accesibilidad y rendimiento definidos en el diseño.
- **Entradas:** Especificaciones de diseño detallado; SRS; estándares de codificación y normas de encriptación del proyecto.
- **Actividades:** Codificar en Python los módulos de extracción de texto (`pypdf`/`pdfplumber`, `python-docx`, `BeautifulSoup`), reconocimiento de jerarquía y metadatos, lectura en tiempo real (TTS), comandos de voz, contextualización previa con IA (omitible y recuperable), traducción Braille (`louis`/`Liblouis`) y persistencia de progreso; implementar el panel de gestión de usuarios, soporte y feedback; programar la reproducción de audios pregrabados, la encriptación de datos sensibles y la autenticación robusta de administradores; escribir pruebas unitarias.
- **Salidas:** Código fuente ejecutable versionado; suite de pruebas unitarias; documentación técnica del código.
- **Recursos:** IDEs, Python y librerías (`pypdf`, `pdfplumber`, `python-docx`, `BeautifulSoup`, `spaCy`, `louis`), SDKs de IA/TTS, Git/GitHub, desarrolladores de software.

#### **Proceso: Integración**

- **Justificación de la selección:** Es crítico debido a la alta heterogeneidad de componentes externos del proyecto; garantiza el acoplamiento sincronizado entre el lector de documentos, la IA de contextualización, la síntesis de voz y el hardware físico Braille vía USB/Bluetooth sin desincronizaciones ni pérdida de foco.
- **Entradas:** Módulos de software implementados y probados unitariamente; APIs externas de NLP y TTS (Amazon Polly, OpenAI/Google AI Studio/Anthropic); controlador `BRLTTY` y líneas físicas Braille.
- **Actividades:** Ensamblar el flujo completo de carga de archivos, contextualización por IA, lectura en voz alta y controles de navegación; integrar la comunicación bidireccional USB/Bluetooth con pantallas Braille mediante `BRLTTY` garantizando sincronización simultánea entre audio y pines táctiles, actualización exclusiva del documento en primer plano y pausa automática con conservación de posición ante conexiones/desconexiones; acoplar el módulo de administración y actualizaciones en segundo plano; ejecutar pruebas de integración.
- **Salidas:** Sistema **Screen Reader** integrado funcional; reportes de pruebas de integración de software, APIs y hardware Braille.
- **Recursos:** Entornos de integración continua (**GitHub Actions**), dispositivos móviles y PC, líneas Braille físicas, controlador `BRLTTY`, desarrolladores.

#### **Proceso: Verificación**

- **Justificación de la selección:** Confirma de manera objetiva y técnica que el software construido cumple exactamente con cada requisito funcional, criterio de aceptación y atributo de calidad (latencia <= 2 s en 99.5% de los casos, contextualización < 3 s, estabilidad sin bloqueos, encriptación y disponibilidad del 99.5%).
- **Entradas:** Sistema integrado funcional; SRS (requisitos funcionales, no funcionales y criterios de aceptación); Plan de Gestión de la Calidad.
- **Actividades:** Ejecutar pruebas funcionales sobre los 7 módulos y sus criterios de aceptación (errores verbales de carga, alerta de hipervínculos, pregunta verbal al desconectar Braille sin voz activa); ejecutar pruebas de rendimiento y estrés verificando carga/lectura/Braille <= 2 s (99.5% de los casos), contextualización IA < 3 s sin bloqueo y estabilidad ante archivos corruptos o alternancia rápida entre PDF, Word y HTML; verificar compatibilidad multiplataforma, encriptación de datos, autenticación administrativa y disponibilidad del 99.5%.
- **Salidas:** Informes de verificación técnica y de estrés; registro de defectos corregidos; evidencia objetiva de cumplimiento normativo y de calidad.
- **Recursos:** Suites de pruebas automatizadas, herramientas de carga y estrés (JMeter/Locust), dispositivos de prueba (smartphones, tabletas, PC, líneas Braille), equipo QA.

#### **Proceso: Transición**

- **Justificación de la selección:** Cubre la puesta en marcha controlada de **Screen Reader** en smartphones, tabletas, PC y entornos piloto (instituciones educativas, bibliotecas y ONG), asegurando que tanto administradores como usuarios finales dispongan de capacitación y documentación accesible.
- **Entradas:** Sistema verificado y aprobado; planes de despliegue multiplataforma; documentación accesible para usuarios y administradores.
- **Actividades:** Desplegar la aplicación en los entornos objetivo (smartphones, tabletas y PC) y en instituciones educativas, bibliotecas y ONG piloto; configurar cuentas iniciales de administrador, canales de soporte y sistema de recepción de feedback; entregar guías de uso y manuales en formatos accesibles (audio/texto estructurado/Braille).
- **Salidas:** Aplicación **Screen Reader** desplegada en entorno operativo; manuales accesibles de usuario y administrador; acta de entrega a entornos piloto.
- **Recursos:** Servidores/tiendas de distribución, instituciones aliadas (bibliotecas, centros educativos, ONG), personal de despliegue y soporte.

#### **Proceso: Validación**

- **Justificación de la selección:** Es fundamental para comprobar con usuarios reales con discapacidad visual en condiciones de uso auténticas que la aplicación resuelve efectivamente las barreras de acceso, ofrece contextualizaciones comprensibles y alcanza las metas de usabilidad (SUS > 68) y satisfacción (> 85%).
- **Entradas:** Sistema desplegado en entorno operativo; necesidades de negocio y de los interesados; metas de usabilidad y satisfacción (SUS > 68 y satisfacción > 85%).
- **Actividades:** Conducir sesiones de pruebas de usabilidad con usuarios reales con discapacidad visual (incluyendo escenarios de uso con línea Braille y contextualización previa por IA); evaluar claridad de la contextualización, coherencia con el documento original y diferenciación auditiva de alertas; aplicar el cuestionario **System Usability Scale (SUS)** y encuestas de satisfacción junto con instituciones aliadas.
- **Salidas:** Informe de validación de usuario; resultados oficiales del puntaje SUS (> 68) e índice de satisfacción (> 85%); acta de aceptación de la solución.
- **Recursos:** Grupo focal de usuarios con discapacidad visual, educadores y ONG, formularios accesibles de evaluación SUS, analistas UX/QA.

#### **Proceso: Mantenimiento**

- **Justificación de la selección:** Forma parte explícita del alcance funcional (Módulos de Gestión de usuarios y Actualización del sistema), ya que la aplicación debe permitir gestionar soporte técnico, recoger feedback de usuarios e instituciones y desplegar mejoras en segundo plano sin interrumpir las sesiones activas.
- **Entradas:** Sistema en operación; feedback y sugerencias enviadas por usuarios finales e instituciones desde la interfaz accesible; tickets de soporte técnico y reportes de fallos.
- **Actividades:** Consultar, categorizar y priorizar el feedback recibido; gestionar y resolver solicitudes de soporte técnico; desarrollar parches, correcciones de accesibilidad y nuevas funcionalidades; ejecutar la instalación de actualizaciones en segundo plano sin interrumpir sesiones de lectura activas; notificar verbalmente los cambios al usuario en su siguiente acceso y registrar el historial de versiones.
- **Salidas:** Nuevas versiones y parches desplegados sin interrupción del servicio; historial actualizado de versiones; tickets de soporte resueltos y feedback atendido.

---

## 3.4

Procesos Excluidos y Justificación del Tailoring (ISO/IEC/IEEE 12207:2017)
De los 30 procesos definidos por la norma ISO/IEC/IEEE 12207:2017, se seleccionaron 19 procesos y se excluyeron 11 para adaptar el marco a un proyecto de desarrollo sin burocracia innecesaria:

Procesos de Acuerdo (Adquisición y Suministro): Se excluyen los procesos formales de licitación y adquisición de terceros, dado que el equipo ejecuta el desarrollo de forma directa y las APIs/librerías empleadas se consumen bajo esquemas estándar sin gestión de proveedores a medida; la formalización comercial del acuerdo con el cliente se consolida directamente en el entregable de Contrato del proyecto.

Habilitadores de la Organización (Gestión del Modelo de Ciclo de Vida, Gestión del Portafolio, Gestión de Recursos Humanos y Gestión del Conocimiento): Excluidos por corresponder a gobierno corporativo multiproyecto que excede el alcance y horizonte de un proyecto único de un estimado de seis meses.

Gestión Técnica (Gestión de Decisiones y Gestión de la Información): Sus actividades esenciales (registro de decisiones técnicas y resguardo documental) se absorben dentro de Planificación del Proyecto, Definición de la Arquitectura y Gestión de la Configuración para mantener agilidad operativa.

Procesos Técnicos (Análisis del Sistema, Operación y Retiro): El análisis técnico de alternativas se integra dentro de Definición de la Arquitectura, mientras que la operación diaria prolongada post-despliegue y el retiro definitivo del software quedan fuera del horizonte inicial de seis meses cubierto por el proyecto.

Recursos: Panel de administración, canal de feedback accesible, pipeline de despliegue continuo, registro de versiones, equipo de soporte y desarrollo.
## 4. Diagrama del mapa de procesos

Elabore un diagrama (herramienta libre) que muestre los tres tipos de procesos y su relación entre sí, y arrástrelo directamente a este editor — GitHub lo sube y genera el enlace automáticamente.

<!-- Arrastra aquí la imagen del mapa de procesos -->


<img width="1080" height="1220" alt="mermaid-diagram-2026-12-03-092244" src="https://github.com/user-attachments/assets/0c9c46d8-130d-4f9f-a36a-7c2d4ad37ad1" />

<!-- Revisado  ✅ -->

<!-- Revisión completa -->
<!-- Revisión  Correcta Juan José -->

  