# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| Análisis de Negocio | Sí, [RNF-06] Nivel de usabilidad aceptable en escala SUS | Establece métricas meta de satisfacción dentro de los objetivos estratégicos |
| Gestión de la Calidad | Sí, [RNF-01] Tiempo máximo de carga e inicio de lectura, [RNF-02] Tiempo de generación de contextualización sin bloqueo, [RNF-03] Latencia máxima de sincronización con línea Braille, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-08] Disponibilidad continua del servicio del 99.5%, [RNF-13] Encriptación y privacidad de documentos y datos de usuario | Establece las reglas y umbrales de calidad no negociables que gobiernan el proyecto |
| Gestión de la Infraestructura | Sí, [RNF-11] Consistencia funcional multiplataforma y multidispositivo | Asegura el correcto funcionamiento de la aplicación en diferentes plataformas y dispositivos |
| Medición | Sí, [RNF-01] Tiempo máximo de carga e inicio de lectura, [RNF-02] Tiempo de generación de contextualización sin bloqueo, [RNF-03] Latencia máxima de sincronización con línea Braille, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-08] Disponibilidad continua del servicio del 99.5% | Permite recolectar y analizar evidencia cuantitativa que demuestre el cumplimiento de los atributos de calidad exigidos |
| Definición de Necesidades y Requisitos de los Interesados | Sí, [RNF-07] Interfaz intuitiva y libre de complejidad estructural, [RNF-13] Encriptación y privacidad de documentos y datos de usuario | Permite satisfacer fielmente las necesidades reales de los interesados |
| Definición de Requisitos del Sistema/Software | Sí, [RNF-01] Tiempo máximo de carga e inicio de lectura, [RNF-02] Tiempo de generación de contextualización sin bloqueo, [RNF-03] Latencia máxima de sincronización con línea Braille, [RNF-04] Fluidez en navegación de menús y explorador de archivos, [RNF-05] Diferenciación sonora entre alertas del sistema y lectura, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-07] Interfaz intuitiva y libre de complejidad estructural, [RNF-08] Disponibilidad continua del servicio del 99.5%, [RNF-09] Tolerancia a fallos y recuperación sin pérdida de progreso, [RNF-10] Validación de estabilidad mediante pruebas de estrés, [RNF-11] Consistencia funcional multiplataforma y multidispositivo, [RNF-12] Interoperabilidad estándar con dispositivos Braille físicos, [RNF-13] Encriptación y privacidad de documentos y datos de usuario, [RNF-14] Autenticación robusta para roles administrativos, [RNF-15] Arquitectura modular y escalable, [RNF-16] Actualización continua sin fricción operativa | Traduce las necesidades de los interesados en especificaciones técnicas y de calidad |
| Definición de la Arquitectura | Sí, [RNF-15] Arquitectura modular y escalable | Permite diseñar una estructura modular, escalable y segura |
| Definición del Diseño | Sí, [RNF-04] Fluidez en navegación de menús y explorador de archivos, [RNF-05] Diferenciación sonora entre alertas del sistema y lectura, [RNF-07] Interfaz intuitiva y libre de complejidad estructural | Detalla la experiencia accesible y la estructura interna de cada módulo |
| Verificación | Sí, [RNF-01] Tiempo máximo de carga e inicio de lectura, [RNF-02] Tiempo de generación de contextualización sin bloqueo, [RNF-03] Latencia máxima de sincronización con línea Braille, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-08] Disponibilidad continua del servicio del 99.5% | Confirma de manera objetiva y técnica que el software construido cumple exactamente con cada requisito funcional, criterio de aceptación y atributo de calidad |
| Transición | Sí, [RNF-11] Consistencia funcional multiplataforma y multidispositivo | Cubre la puesta en marcha controlada de ScreenReader en smartphones, tabletas, PC y entornos piloto |
| Validación | Sí, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-10] Validación de estabilidad mediante pruebas de estrés | Comprueba con usuarios reales que la aplicación resuelve efectivamente las barreras de acceso y alcanza las metas de usabilidad |
| Mantenimiento | Sí, [RNF-15] Arquitectura modular y escalable | Forma parte explícita del alcance funcional: Módulos de Gestión de usuarios y Actualización del sistema |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| Gestión de Riesgos | Sí, [RSG-01] OCR falla en documentos escaneados o imágenes, [RSG-02] Lectura incorrecta o poco natural (pronunciación, siglas, tablas), [RSG-03] No se cumple el inicio de lectura en menos de 3 s, [RSG-04] Orden de lectura erróneo por documentos sin estructura, [RSG-05] Incompatibilidad multiplataforma o con lectores de pantalla existentes, [RSG-06] Comandos de voz poco fiables (ruido, acentos regionales), [RSG-07] No hay acceso a usuarios con discapacidad visual para las pruebas, [RSG-08] Exposición de documentos o datos personales, [RSG-09] Dependencia de APIs o servicios de terceros (caídas, cuotas, costos), [RSG-10] Violación de derechos de autor o licencias, [RSG-11] Crecimiento de alcance (scope creep), [RSG-12] Subestimación del esfuerzo de OCR e IA y retraso del cronograma, [RSG-13] Baja disponibilidad o dependencia de un solo integrante, [RSG-14] Requisitos ambiguos o contradictorios (3 s vs 2 s), [RSG-15] No se alcanza SUS > 68 ni satisfacción > 85 %, [RSG-16] Mantenibilidad: actualizaciones que interrumpen el servicio | Anticipa y mitiga riesgos técnicos y operativos de ScreenReader |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| Definición de Requisitos del Sistema/Software | Sí, [ACT-07] ([Especificación de requisitos funcionales y no funcionales](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/85)), [ACT-08] ([Formulación de issues de módulos [MOD]](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/86)), [ACT-10] ([Especificación de interfaces externas (APIs, BRLTTY, TTS)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/88)) | Es el inicio técnico de la cadena: sus salidas (línea base de RF, RNF e interfaces) son predecesoras directas de arquitectura, diseño y construcción. Un retraso en cerrar ambigüedades como la de [RSG-14] desplaza toda la ruta crítica. |
| Definición de la Arquitectura | Sí, [ACT-09] ([Diseño de arquitectura modular y diagramas de componentes](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/87)) | Fija la estructura modular ([RNF-15]) de la que dependen el diseño detallado y la integración sincronizada de OCR, síntesis de voz, IA y hardware Braille. |
| Definición del Diseño | Sí, [ACT-11] ([Diseños UX/UI accesibles (WCAG 2.1 AA)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/89)) | Detalla la interfaz accesible y los flujos de interacción; sin el diseño aprobado bajo WCAG 2.1 AA no se puede iniciar la construcción. |
| Implementación | Sí, [ACT-12] ([Iteración 1: Núcleo de carga y motor TTS/Voz](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/90)), [ACT-13] ([Iteración 2: Integración hardware Braille y navegación](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/91)), [ACT-14] ([Iteración 3: Motor contextualización IA y feedback](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/92)) | Concentra el mayor esfuerzo estimado del cronograma y la mayor incertidumbre técnica ([RSG-12], subestimación de OCR, Braille e IA). |
| Integración | Sí, [ACT-15] ([Pruebas unitarias e integración Hardware/Software](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/93)) | Valida el acoplamiento bidireccional entre el software Python, las APIs externas y los dispositivos físicos Braille (`BRLTTY`/`louis`) antes de las pruebas de estrés. |
| Verificación | Sí, [ACT-16] ([Pruebas de estrés y latencia](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/94)) | Comprueba los RNF medibles ([RNF-01], [RNF-02], [RNF-03], [RNF-08]) antes de pasar a usuarios reales; cualquier hallazgo genera retrabajo directo sobre la ruta crítica. |
| Validación | Sí, [ACT-18] ([Pruebas de usabilidad con usuarios finales](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-16/issues/96)) | Cierra la ruta crítica técnica: depende de contar con usuarios con discapacidad visual ([RSG-07]) y de alcanzar un puntaje SUS > 68 ([RNF-06]) y satisfacción > 85 %. |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, se seleccionaron tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| Definición de Requisitos del Sistema/Software ([07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos)) | Calidad, riesgos y ruta crítica | Es el proceso con más requisitos de calidad asociados: interviene en los 16 RNF, concentrando el 36,4 % de las relaciones de la tabla 1.1. Además, es la raíz de dos riesgos: la ambigüedad entre 3 s y 2 s ([RSG-14]) y el crecimiento de alcance ([RSG-11]), y abre la ruta crítica técnica ([ACT-07], [ACT-08], [ACT-10]). Un error aquí se propaga a arquitectura, diseño, verificación y validación. |
| Gestión de Riesgos ([07e-Proceso-Gestion-Riesgos](07e-Proceso-Gestion-Riesgos)) | Riesgos y cronograma (presupuesto/contingencias) | Es el único proceso que cubre el 100 % de los 16 riesgos del registro (tabla 1.2). Si falla, los cinco riesgos críticos ([RSG-01], [RSG-03], [RSG-07], [RSG-12] y [RSG-14]) se materializan sin tratamiento, afectando directamente la ruta crítica ([ACT-12] a [ACT-18]) y el cálculo de las reservas de contingencia del presupuesto ([ACT-02], [ACT-04]). |
| Validación ([07c-Proceso-Validacion](07c-Proceso-Validacion)) | Calidad, riesgos y ruta crítica | Es importante evaluar si el software que se construyó cumple con su objetivo; de lo contrario, no será de utilidad para el usuario final ni resolverá los problemas que pretendía resolver en un inicio. Es el único proceso que contrasta el producto con usuarios reales ([RNF-06] de usabilidad SUS y [RNF-10] de pruebas de estrés), depende de un riesgo crítico ([RSG-07]) y cierra la ruta crítica ([ACT-18]); un fallo aquí se detecta tarde, cuando corregir es más costoso. |

### 2.1 Análisis de Pareto (relaciones proceso–RNF de la tabla 1.1)

| Proceso | RNF asociados | % | % acumulado |
|---|---|---|---|
| Definición de Requisitos del Sistema/Software | 16 | 36,4 % | 36,4 % |
| Gestión de la Calidad | 6 | 13,6 % | 50,0 % |
| Medición | 5 | 11,4 % | 61,4 % |
| Verificación | 5 | 11,4 % | 72,7 % |
| Definición del Diseño | 3 | 6,8 % | 79,5 % |
| Definición de Necesidades y Requisitos de los Interesados | 2 | 4,5 % | 84,1 % |
| Validación | 2 | 4,5 % | 88,6 % |
| Análisis de Negocio, Gestión de la Infraestructura, Definición de la Arquitectura, Transición y Mantenimiento | 1 cada uno | 11,4 % | 100 % |

Cinco de los doce procesos concentran cerca del 80 % de las relaciones con requisitos de calidad. El proceso de requisitos es el primero con diferencia. Gestión de Riesgos se selecciona por la tabla 1.2 (cubre el 100 % de los riesgos) y Validación por su papel en la ruta crítica y en los riesgos críticos, aunque por conteo de RNF no está entre los cinco primeros.

> Por cada proceso de esta tabla se crea una página de caracterización a partir del molde [07b-Molde-Caracterizacion-Proceso](07b-Molde-Caracterizacion-Proceso): [07c-Proceso-Validacion](07c-Proceso-Validacion), [07d-Proceso-Definicion-Requisitos](07d-Proceso-Definicion-Requisitos) y [07e-Proceso-Gestion-Riesgos](07e-Proceso-Gestion-Riesgos), enlazadas desde esta tabla y desde `_Sidebar.md`.  