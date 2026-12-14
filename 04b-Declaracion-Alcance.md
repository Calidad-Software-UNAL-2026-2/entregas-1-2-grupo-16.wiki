# Paso 4 — Tailoring normativo de planificación del proyecto

## 04b Declaración de Alcance, EDT y Entregables del Proyecto
### Paso 4.1 - 4.2 — Declaración de Alcance, EDT e Índice de Entregables

---

## 1. Objetivos del Proyecto

El proyecto **ScreenReader** tiene como propósito fundamental desarrollar una herramienta de software accesible que elimine las barreras de acceso a la información escrita para personas con discapacidad visual y sordoceguera. Los objetivos se clasifican en tres dimensiones clave:

| Categoría | Objetivo | Criterio de Medición / Umbral de Aceptación |
| :--- | :--- | :--- |
| **Técnico y Rendimiento** | Garantizar un procesamiento ágil y en tiempo real de los documentos cargados. | Tiempo de carga e inicio de lectura/narración táctil 2 segundos en el 99.5% de los casos (documentos PDF, Word y HTML de hasta 50 páginas). Latencia de sincronización con líneas Braille <2 segundos. Tiempo de generación de contextualización por IA <3 segundos. |
| **Confiabilidad y Disponibilidad** | Ofrecer continuidad en el servicio sin interrupciones operativas ni pérdida de datos. | Disponibilidad del servicio del 99.5% (uptime mensual). 0% de cierres inesperados (crash rate) ante desconexiones de periféricos o archivos corruptos, conservando la posición exacta de lectura. |
| **Usuario e Inclusión** | Asegurar una experiencia accesible e intuitiva respaldada por la satisfacción del usuario. | Obtener un puntaje superior a 68 puntos en la escala SUS (System Usability Scale) y un índice de satisfacción general superior al 85% en pruebas con usuarios finales. Cumplimiento del 100% de WCAG 2.1 Nivel AA. |

---

## 2. Restricciones del Proyecto

El desarrollo del proyecto está sujeto a restricciones operativas, tecnológicas, normativas y de gestión que condicionan la ejecución del trabajo:

| Tipo de Restricción | Descripción de la Restricción |
| :--- | :--- |
| **Tiempo y Gestión** | El proyecto debe ejecutarse estrictamente dentro de un horizonte de 6 meses académicos, estructurado en 8 pasos metodológicos bajo los marcos ISO/IEC/IEEE 12207:2017, CMMI y BABOK v3. |
| **Plataforma y Flujo GitHub** | Es obligatorio gestionar todos los artefactos mediante el flujo de GitHub asignado (Wiki para narrativa, Issues con labels/formularios para requisitos/riesgos/actividades, Projects para tableros y Actions para la automatización). |
| **Tecnológica y Lenguaje** | El núcleo de la aplicación debe desarrollarse en Python 3.x, integrando librerías especializadas de extracción (`pypdf`, `python-docx`, `beautifulsoup`), PLN/IA (`spaCy`, APIs de IA), motores TTS (Amazon Polly / Vosk) y conectividad Braille (`louis`, BRLTTY). |
| **Normativa y Accesibilidad** | Es obligatorio cumplir las pautas de accesibilidad WCAG 2.1 Nivel AA, la norma ISO/IEC/IEEE 29148 para especificación de requisitos y la ISO 16326:2009 para la consolidación del PMP. |

---

## 3. Alcance (In-Scope)

El alcance del sistema contempla la implementación integral de los 7 módulos funcionales especificados en la línea base de requisitos:

1. **Módulo 01: Carga de documentos:** Selección y procesamiento de archivos en formatos PDF, Word (`.docx`) y HTML mediante comandos de voz o interfaz gráfica accesible, con narración de progreso e indicación verbal de errores.
2. **Módulo 02: Lectura en tiempo real:** Reconocimiento de estructura jerárquica (títulos, párrafos, hipervínculos) y reproducción en voz alta utilizando voces sintetizadas multilingües/naturales.
3. **Módulo 03: Controles de navegación:** Pausa, reanudación, avance/retroceso por párrafos, secciones o páginas mediante comandos de voz o botones accesibles en pantalla.
4. **Módulo 04: Gestión de usuarios y soporte:** Administración de cuentas de usuario por parte del administrador, consulta de estados, gestión de solicitudes de soporte técnico y verificación automática de accesibilidad de documentos.
5. **Módulo 05: Actualización del sistema:** Canal accesible para envío de retroalimentación de usuarios, despliegue de parches de mejora en segundo plano sin interrupción de lecturas activas y notificación verbal de novedades.
6. **Módulo 06: Compatibilidad con Líneas Braille:** Detección automática vía USB/Bluetooth de dispositivos físicos Braille, traducción en tiempo real con la librería `louis`, controlador BRLTTY, uso de botones del periférico como control de navegación y soporte de lectura silenciosa.
7. **Módulo 07: Generación automática de contextualización previa:** Análisis del documento con algoritmos de IA/PLN para narrar una síntesis previa del contenido antes de la lectura completa, con comandos de voz para omitir o recuperar la introducción bajo demanda.

---

## 4. Fuera de Alcance (Out-of-Scope)

Con el fin de evitar ambigüedades y preservar la viabilidad dentro del horizonte de 6 meses, se excluyen explícitamente los siguientes elementos:

1. **Edición o modificación de documentos fuente:** La aplicación es exclusivamente un lector y contextualizador de pantalla; no incluye herramientas de procesamiento de texto, edición de contenido ni reescritura de archivos PDF/Word.
2. **Conversión táctil de gráficos o esquemas complejos:** No se incluye la generación de modelos táctiles 3D ni diagramas complejos para periféricos especializados; la salida Braille se limita estrictamente a la traducción de texto y caracteres alfanuméricos.
3. **Desarrollo de hardware Braille propietario:** El proyecto no abarca el diseño o fabricación de dispositivos físicos Braille; el sistema se conecta e interoperará exclusivamente con hardware comercial estándar mediante protocolos USB/Bluetooth y BRLTTY.
4. **Módulos comerciales o pasarelas de pago:** Al tratarse de un proyecto académico y social de accesibilidad universal, no se implementarán módulos de suscripción, cobro ni integración con pasarelas de pago.
5. **Soporte operativo continuo post-despliegue:** El mantenimiento del sistema y la atención de soporte técnico se limitan a la ventana del proyecto de 6 meses; la operación a largo plazo queda fuera del alcance actual.

---

## 5. Estructura de Desglose del Trabajo (EDT / WBS)

La EDT se organiza jerárquicamente a partir de los entregables del PMP y las iteraciones del ciclo de vida del proyecto:

<img width="1373" height="1751" alt="CS drawioMOD" src="https://github.com/user-attachments/assets/c220ec7e-1c92-4b57-a9fa-d4f366371c6a" />

## 6. Índice de Entregables del Proyecto

La siguiente tabla constituye el índice maestro consolidado de todos los artefactos exigidos por la rúbrica del proyecto, indicando su ubicación exacta en el repositorio de GitHub y su contenido estructurado:

| Artefacto | Ubicación en GitHub | Contenido del Entregable según la Rúbrica |
| --- | --- | --- |
| **Extensión del modelo verbal** | Wiki: [[01-Extension-Modelo-Verbal]] | Funcionalidades adicionales propuestas por el equipo (Compatibilidad Braille y Contextualización IA) con sus respectivos requisitos de calidad y justificación. |
| **Tailoring de requisitos (Referencia)** | Wiki: [[02a-Tailoring-Normativo-Requisitos]] | Caso ilustrativo de referencia sobre cómo adaptar la ISO/IEC/IEEE 12207 y CMMI con BABOK v3. |
| **Actores** | Wiki: [[02b-Actores]] | Definición de roles del sistema: Usuario final con discapacidad visual, Administrador, Instituciones y Desarrolladores. |
| **Necesidades del negocio** | Wiki: [[02c-Necesidades-Negocio]] | Problema de negocio de alto nivel (N-01 a N-06) enfocado en la eliminación de barreras digitales e inclusión. |
| **Necesidades de los interesados** | Wiki: [[02d-Necesidades-Interesados]] | Expectativas y requerimientos detallados de cada actor para dar cumplimiento a las necesidades de negocio. |
| **Requisitos de interfaz** | Wiki: [[02e-Requisitos-Interfaz]] | Especificación de librerías (`pypdf`, `python-docx`, `beautifulsoup`, `louis`, `Vosk`) y controladores de hardware (`BRLTTY`). |
| **Requisitos funcionales y no funcionales** | `Issues` (`tipo:modulo`, `tipo:funcional`, `tipo:no-funcional`) + `Project: Registro de Requisitos` | Requisitos atómicos con historias de usuario, criterios de aceptación, métricas, umbrales y trazabilidad (38 RF y 16 RNF). |
| **Mapa de procesos (Completo)** | Wiki: [[03a-Mapa-Procesos-Caracterizacion]] | Caracterización formal (Entradas, Actividades, Salidas, Recursos) de procesos estratégicos, de apoyo y clave según ISO 12207:2017. |
| **Mapa de procesos (Clave, generado)** | `docs/mapa-procesos.md` | Documento interactivo generado automáticamente mediante workflow de GitHub Actions. |
| **Tailoring de planificación (Referencia)** | Wiki: [[04a-Tailoring-Normativo-Planificacion-Proyecto]] | Ejemplo resuelto de tailoring de planificación para la ISO 12207 y CMMI. |
| **Alcance, EDT y entregables** | Wiki: [[04b-Declaracion-Alcance]] | Objetivos, restricciones, alcance in-scope/out-of-scope, WBS jerárquico e índice maestro de entregables. |
| **Modelo de ciclo de vida** | Wiki: [[04c-Modelo-Ciclo-Vida]] | Definición, orden de procesos, justificación técnica y diagrama gráfico del Modelo Iterativo. |
| **Introducción a gestión de riesgos** | Wiki: [[05a-Intro-Gestion-Riesgos]] | Tailoring normativo de gestión de riesgos (ISO 12207 y CMMI) con citas textuales y estrategia del equipo. |
| **Registro de riesgos** | `Issues` (label `riesgo`) + `Project: Registro de Riesgos` | Matriz de riesgos identificados (`[RSG-XX]`) con causa, efecto, responsable, análisis cualitativo y plan de acción. |
| **Introducción a estimación + FPA/Poker** | Wiki: [[06a-Intro-Estimacion]] | Tailoring normativo de estimación, adjunto de hoja de cálculo con FPA (Puntos de Función) y Planning Poker. |
| **Cronograma, PERT y ruta crítica** | `Issues` (label `actividad`) + `Project: vista Roadmap` | Hitos (Milestones), actividades (`[ACT-XX]`), estimaciones PERT, identificación de ruta crítica y diagrama de Gantt. |
| **Presupuesto y curva S** | Wiki: [[06b-Presupuesto-Curva-S]] | Presupuesto detallado con reservas de contingencia y gestión, integrado con tabla y gráfico de Curva S. |
| **Aplicación normativa (Selección Pareto)** | Wiki: [[07a-Aplicacion-Normativa]] | Selección justificada de mínimo 3 procesos críticos que puedan representar la causa raíz de fallos. |
| **Caracterización de procesos normativos** | Wiki: `07c-Proceso-Nombre`, `07d-...` (copiados de `07b`) | Caracterización exhaustiva por proceso seleccionado con citas textuales de ISO 12207 y CMMI, más narrativa de implementación. |
| **Plan de Gestión del Proyecto (PMP)** | Wiki: [[08a-PMP]] | Documento consolidado que articula los Pasos 1 al 7 bajo la estructura formal de la ISO 16326:2009. |
| **Contrato del proyecto** | Wiki: [[08b-Contrato]] | Contrato formal adaptado al dominio de accesibilidad, incluyendo cláusulas de alcance, entregables, riesgos y penalizaciones. |

---   