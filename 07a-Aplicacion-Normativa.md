# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| Análisis de Negocio | Sí, [RNF-06] Nivel de usabilidad aceptable en escala SUS | Establece métricas meta de satisfacción dentro de los objetivos estratégicos |
| Gestión de la Calidad | Sí, [RNF-01] Tiempo máximo de carga e inicio de lectura, [RNF-02] Tiempo de generación de contextualización sin bloqueo, [RNF-03] Latencia máxima de sincronización con línea Braille, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-08] Disponibilidad continua del servicio del 99.5%, [RNF-13] Encriptación y privacidad de documentos y datos de usuario | Establece las reglas y umbrales de calidad no negociables que gobiernan el proyecto |
| Gestión de la Infraestructura | Sí, [RNF-11] Consistencia funcional multiplataforma y multidispositivo | Asegura el correcto funcionamiento de la aplicación en diferentes plataformas y dispositivos|
| Medición | Sí, [RNF-01] Tiempo máximo de carga e inicio de lectura, [RNF-02] Tiempo de generación de contextualización sin bloqueo, [RNF-03] Latencia máxima de sincronización con línea Braille, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-08] Disponibilidad continua del servicio del 99.5% | Permite recolectar y analizar evidencia cuantitativa que demuestre el cumplimiento de los atributos de calidad exigidos |
| Definición de Necesidades y Requisitos de los Interesados | Sí, [RNF-07] Interfaz intuitiva y libre de complejidad estructural, [RNF-13] Encriptación y privacidad de documentos y datos de usuario| Permite satisfacer fielmente las necesidades reales de los interesados |
| Definición de Requisitos del Sistema/Software | Sí, [RNF-01] Tiempo máximo de carga e inicio de lectura, [RNF-02] Tiempo de generación de contextualización sin bloqueo, [RNF-03] Latencia máxima de sincronización con línea Braille, [RNF-04] Fluidez en navegación de menús y explorador de archivos, [RNF-05] Diferenciación sonora entre alertas del sistema y lectura, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-07] Interfaz intuitiva y libre de complejidad estructural, [RNF-08] Disponibilidad continua del servicio del 99.5%, [RNF-09] Tolerancia a fallos y recuperación sin pérdida de progreso, [RNF-10] Validación de estabilidad mediante pruebas de estrés, [RNF-11] Consistencia funcional multiplataforma y multidispositivo, [RNF-12] Interoperabilidad estándar con dispositivos Braille físicos, [RNF-13] Encriptación y privacidad de documentos y datos de usuario, [RNF-14] Autenticación robusta para roles administrativos, [RNF-15] Arquitectura modular y escalable, [RNF-16] Actualización continua sin fricción operativa| Traduce las necesidades de los interesados en especificaciones técnicas y de calidad |
| Definición de la Arquitectura | Sí, [RNF-15] Arquitectura modular y escalable | Permite diseñar una estructura modular, escalable y segura |
| Definición del Diseño | Sí, [RNF-04] Fluidez en navegación de menús y explorador de archivos, [RNF-05] Diferenciación sonora entre alertas del sistema y lectura, [RNF-07] Interfaz intuitiva y libre de complejidad estructural | Detalla la experiencia accesible y la estructura interna de cada módulo |
| Verificación | Sí, [RNF-01] Tiempo máximo de carga e inicio de lectura, [RNF-02] Tiempo de generación de contextualización sin bloqueo, [RNF-03] Latencia máxima de sincronización con línea Braille, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-08] Disponibilidad continua del servicio del 99.5% | Confirma de manera objetiva y técnica que el software construido cumple exactamente con cada requisito funcional, criterio de aceptación y atributo de calidad |
| Transición | Sí, [RNF-11] Consistencia funcional multiplataforma y multidispositivo | Cubre la puesta en marcha controlada de ScreenReader en smartphones, tabletas, PC y entornos piloto |
| Validación | Sí, [RNF-06] Nivel de usabilidad aceptable en escala SUS, [RNF-10] Validación de estabilidad mediante pruebas de estrés | Comprobar con usuarios reales que la aplicación resuelve efectivamente las barreras de acceso y alcanza las metas de usabilidad |
| Mantenimiento | Sí, [RNF-15] Arquitectura modular y escalable | Forma parte explícita del alcance funcional: Módulos de Gestión de usuarios y Actualización del sistema |


### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| Gestión de Riesgos | Sí, [RSG-01] OCR falla en documentos escaneados o imágenes, [RSG-02] Lectura incorrecta o poco natural (pronunciación, siglas, tablas), [RSG-03] No se cumple el inicio de lectura en menos de 3 s, [RSG-04] Orden de lectura erróneo por documentos sin estructura, [RSG-05] Incompatibilidad multiplataforma o con lectores de pantalla existentes, [RSG-06] Comandos de voz poco fiables (ruido, acentos regionales), [RSG-07] No hay acceso a usuarios con discapacidad visual para las pruebas, [RSG-08] Exposición de documentos o datos personales, [RSG-09] Dependencia de APIs o servicios de terceros (caídas, cuotas, costos), [RSG-10] Violación de derechos de autor o licencias, [RSG-11] Crecimiento de alcance (scope creep), [RSG-12] Subestimación del esfuerzo de OCR e IA y retraso del cronograma, [RSG-13] Baja disponibilidad o dependencia de un solo integrante, [RSG-14] Requisitos ambiguos o contradictorios (3 s vs 2 s), [RSG-15] No se alcanza SUS > 68 ni satisfacción > 85 %, [RSG-16] Mantenibilidad: actualizaciones que interrumpen el servicio | Anticipar y mitigar riesgos técnicos y operativos de ScreenReader |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| | | |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
|Escoger|---|---|
|Escoger|---|---|
| Gestión de la calidad | Calidad | Se asegura que todos los ítems de calidad se cumplan a cabalidad. Cualquiera de ellos que falle provocaría una mala percepción del cliente y puede llegar a ser crítico para la seguridad de los usuarios |

> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.
