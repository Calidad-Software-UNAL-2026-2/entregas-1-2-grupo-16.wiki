# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Redactar una breve introducción de cómo el equipo abordará la
estimación de esfuerzos, el cronograma y el presupuesto, mediante un
ejercicio de *tailoring* de los procesos correspondientes de la norma
de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y
prácticas específicas y genéricas del CMMI asociados a dichos procesos.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes
> del equipo realice un ejercicio completo e independiente de
> *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

## 1. Introducción
### 1.1 Propósito del documento
En esta sección se detalla cómo se abordará el proceso de estimación de esfuerzos, presupuesto y cronograma del proyecto, siguiendo el estándar ISO/IEC/IEEE 12207:2017 y las prácticas complementarias de CMMI. Su objetivo es definir la duración total, el costo y los recursos necesarios para la realización y entrega, así como asignar los roles y responsabilidades de acuerdo con las capacidades del equipo. Para lograrlo, el proceso integrará los resultados obtenidos mediante los métodos de Análisis de Puntos de Función (FPA) y Planning Poker.

### 1.2 Documentos complementarios de esta sección
|Página / artefacto|Qué contiene|Relación con este documento|
|---|---|---|
|Issues + vista Registro de Requisitos|Requisitos funcionales y no funcionales|Insumo para la ejecución de las técnicas FPA y Planning Poker|
|[02e-Requisitos-Interfaz](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/02e-Requisitos-Interfaz)|Interacciones con otros sistemas|Permite identificar recursos y costos adicionales que se tendrán en cuenta en la realización del proyecto|
|[03a-Mapa-Procesos-Caracterizacion](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/03a-Mapa-Procesos-Caracterizacion)|Mapa de procesos|Ubica este proceso dentro del conjunto de procesos del proyecto|
|[04b-Declaracion-Alcance](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/04b-Declaracion-Alcance)|Alcance, entregables y EDT/WBS|Permite conocer hitos clave en el desarrollo del proyecto, lo que facilita programar secciones de tiempo más manejables y calcular una línea base de costos más fundamentada|
|[04c-Modelo-Ciclo-Vida](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/04c-Modelo-Ciclo-Vida)|Modelo de ciclo de vida seleccionado y justificado|Da una orientación a cómo se debe distribuir el presupuesto y manejar los tiempos según el modelo de ciclo de vida elegido|
|[05a-Intro-Gestion-Riesgos](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/05a-Intro-Gestion-Riesgos)|Introducción a los riesgos del proyecto|Provee información que permite prever retrasos en el cronograma, gastos imprevistos y capacidad de trabajo|

## 2. Uso y adaptación de las normas.
### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1.3 (Proceso de Planificación del Proyecto)
Todo proyecto debe ser viable en esfuerzos, cronograma y presupuesto. Con el Proceso de Planeación de Proyecto se busca desarrollar y producir planes de proyecto efectivos y factibles. Para este paso nos interesa establecer cronogramas y recursos necesarios para la realización de tareas.

De la norma ISO/IEC/IEEE 12207:2017 se tomaron las siguientes tareas y actividades que permitirán llevar a cabo este propósito.
|Actividad de 6.3.1.3|Decisión|Justificación|
|---|---|---|
|**a) Definir el proyecto:** (tareas a.1: Identificar objetivos y restricciones del proyecto, y a.5: Definir y mantener los procesos que se aplicarán al proyecto)|**Parcial**|Se adapta exclusivamente la identificación de objetivos, **restricciones** y procesos que afecten directamente costos y tiempos de ejecución del proyecto|
|**b) Plan de Proyecto y Gestión Técnica:** (tareas b.1: Definir y mantener un cronograma de proyecto basado en objetivos técnicos y de gestión y estimación de esfuerzos; b.2: Definir los criterios de logro para las puertas de decisión de cada etapa del ciclo de vida, las fechas de entrega y las principales dependencias de entradas y salidas externas; b.3: Definir los costos y planear un presupuesto; b.4 y b.5?)|**Parcial**|Gestionan tiempos de entrega, duración, dependencia y secuencia de actividades, así como factores que influyen en los costos del proyecto|
|c) Activar el proyecto|**No aplica**|Da inicio a la ejecución del Plan de Proyecto, actividad que no abordamos en este curso|

### 2.2 Prácticas genéricas según la normativa CMMI
| Práctica genérica | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|
| **GP 2.2 Planificar el proceso** | Definir cómo se ejecutará el proceso | En este caso usa el plan breve de la rúbrica del proyecto *(Para los demás procesos deberán redactarlo como un apartado más de este mismo documento)* con pasos secuenciales y criterio de salida |
| **GP 2.3 Proveer recursos** | Disponer de los recursos para ejecutarlo | GitHub como sistema habilitante, tiempo de trabajo del equipo y documentos de referencia |
| **GP 2.4 Asignar responsabilidades** | Designar responsables | Los responsables (Rol o Persona) son caracterizados en la narrativa de implementación |
| **GP 2.6 Administrar la configuración** | Controlar versiones y líneas base | Historial de la wiki y de los Issues; línea base aprobada por el equipo |
| **GP 2.7 Identificar e involucrar a los interesados** | Determinar quiénes intervienen y cómo | Interesados hipotéticos; el docente o monitor aclara dudas |

### 2.3 Prácticas específicas según la normativa CMMI
Actividades complementarias a la norma ISO/IEC/IEEE 12207:2017. Incluyen las actividades necesarias para estimar esfuerzos, costos y establecer el cronograma del proyecto.

|Objetivo/Práctica|Aplicación|
|---|---|
|**SG 1 Establecer estimaciones**|Aplica|
|SP 1.4 Estimar esfuerzo y costo del proyecto|Aplica: Es el núcleo de este paso, aquí se ejecutan las técnicas FPA y Planning Poker para cuantificar horas/hombre y costos directos del proyecto|
|**SG 2 Desarrollar el plan de proyecto**|Aplica|
|SP 2.1 Establecer el cronograma y el presupuesto del proyecto|Aplica: Transforma las estimaciones de esfuerzo (SP 1.4) en una línea base de tiempo (ruta crítica/PERT) y dinero (Curva S)|
|SP 2.4 Planificar recursos necesarios para el proyecto|Aplica: Permite definir los perfiles técnicos, roles y equipamiento necesarios para ejecutar las tareas estimadas en el cronograma|
|**SG 3 Obtener el compromiso de los interesados acerca del plan de proyecto**|Aplica|
|SP 3.3 Ajustar el plan de proyecto para reflejar recursos estimados vs. disponibles|Aplica: Es indispensable para equilibrar la carga de trabajo y ajustar el alcance o las fechas según la disponibilidad real del equipo de la compañía|

## 3. Narración del proceso

### 3.1 Describir y delimitar el proyecto: ...

---

## Estimación de esfuerzos (FPA + Planning Poker)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | | |
| Planning Poker | | |

<!-- Arrastra aquí el archivo de Excel con el detalle completo -->

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
