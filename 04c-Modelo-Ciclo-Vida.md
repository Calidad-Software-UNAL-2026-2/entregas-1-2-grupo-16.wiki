## 04c Modelo de Ciclo de Vida del Proyecto

### Paso 4.4 — Definición y Justificación del Modelo de Ciclo de Vida

#### 1. Modelo Seleccionado

Para la ejecución del proyecto **ScreenReader**, el equipo ha seleccionado el **Modelo de Ciclo de Vida Iterativo** (organizado en ciclos incrementales de desarrollo y evaluación).

Bajo este modelo, el sistema no se construye como un bloque monolítico en una única pasada (como en la cascada tradicional), sino que se subdivide en iteraciones consecutivas de alcance controlado. Cada iteración abarca las fases de análisis fino, diseño, implementación, integración de componentes y pruebas de verificación, permitiendo obtener versiones operativas del software que incrementan progresivamente sus capacidades.

#### 2. Orden y Relación entre los Procesos Seleccionados

El flujo de trabajo articula los procesos del ciclo de vida caracterizados en el Paso 3 (según el estándar ISO/IEC/IEEE 12207:2017) organizándolos en tres iteraciones principales de construcción, enmarcadas por fases iniciales de requisitos/arquitectura y fases finales de validación/transición:

<img width="900" height="938" alt="DiagramaflujoCS drawio" src="https://github.com/user-attachments/assets/b62a027f-9c55-4394-80ee-d74a0eacf841" />

**Detalle de la Relación de Procesos por Fase:**

1. **Fase Inicial de Fundamentación:**
   1. **Análisis de Requisitos e Ingeniería:** Se capturan las necesidades de los interesados (BABOK v3) y se establece la línea base de requisitos aprobada.
   2. **Definición de la Arquitectura y Diseño:** Se diseña la estructura modular de Python, definiendo las interfaces para los componentes de lectura, audio, hardware Braille y servicios de IA.

2. **Fase de Desarrollo Iterativo (Iteraciones 1 a 3):**
   1. **Iteración 1 — Núcleo de Lectura Vocal:** Implementación de los módulos de Carga de documentos (PDF, Word, HTML) y Lectura en tiempo real (motor TTS). Se ejecutan pruebas unitarias y de integración temprana.
   2. **Iteración 2 — Integración de Hardware Braille y Navegación:** Incorporación del soporte para periféricos Braille (`louis`, BRLTTY), lectura táctil sincronizada con el audio y mapeo de botones físicos para el control de navegación.
   3. **Iteración 3 — Inteligencia Artificial y Actualizaciones:** Implementación del motor de contextualización previa con PLN/IA y del módulo de actualización en segundo plano sin interrupción del servicio junto con el canal de retroalimentación.

3. **Fase de Verificación de Calidad y Pruebas de Estrés:**
   1. Ejecución de pruebas automatizadas y de rendimiento para comprobar los tiempos de respuesta (2 segundos para inicio de lectura y traducción Braille, <3 segundos para contextualización IA) y la disponibilidad del 99.5%.

4. **Fase de Validación y Transición:**
   1. Evaluación del sistema completo mediante sesiones de pruebas de usabilidad con usuarios finales reales con discapacidad visual, aplicando el cuestionario System Usability Scale (SUS) para certificar un puntaje >68 y un índice de satisfacción > 85%. Despliegue de la solución.

#### 3. Justificación de la Elección del Modelo Iterativo

La adopción del Modelo Iterativo responde a los desafíos técnicos, normativos y operacionales específicos del dominio de **ScreenReader**:

1. **Mitigación Temprana de Riesgos Técnicos Críticos:**
   - La integración con hardware físico (pantallas Braille a través de controladores BRLTTY y la librería `louis`) y el uso de modelos de lenguaje para contextualización generan incertidumbre en latencia y compatibilidad. El modelo iterativo permite construir y probar la integración física desde la Iteración 2, refinando los algoritmos antes de la entrega final y evitando fallos estructurales tardíos.

2. **Validación Continua de Usabilidad Accesible (SUS > 68):**
   - En herramientas de tecnología asistencial para personas con discapacidad visual, la usabilidad no se puede evaluar únicamente al final del proyecto. Desarrollar de manera iterativa permite realizar evaluaciones continuas de interacción por voz y navegación táctil en cada versión parcial, garantizando que el producto alcance el umbral exigido (SUS>68 e índice de satisfacción > 85%).

3. **Alineación con el Flujo de Trabajo Colaborativo (Google Docs e Issues de GitHub):**
   - El enfoque iterativo encaja de manera natural con la metodología de trabajo del equipo (redacción preliminar y revisión en Google Docs compartidos, seguida del registro ordenado de requisitos en Issues y tableros Project). Permite liberar paquetes de trabajo incrementales, facilitando *commits* específicos, revisiones cruzadas entre integrantes y una trazabilidad transparente en el repositorio.

4. **Gestión Flexible de la Complejidad Tecnológica:**
   - Al aislar la lógica de lectura básica (Iteración 1) de la integración Braille (Iteración 2) y del motor de IA (Iteración 3), el equipo puede enfocar sus recursos de desarrollo y aseguramiento de calidad por capas, evitando la sobrecarga cognitiva de abordar todos los módulos complejos en un solo bloque de codificación.

<!-- Revisado  ✅ -->

<!-- Revisión completa hasta 04c -->   