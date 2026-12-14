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
|[02e-Requisitos-Interfaz](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/02e-Requisitos-Interfaz)|Interacciones con otros sistemas|Permite identificar recursos externos que facilitarán el desarrollo del proyecto, con sus respectivos costos|
|[03a-Mapa-Procesos-Caracterizacion](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/03a-Mapa-Procesos-Caracterizacion)|Mapa de procesos|Ubica este proceso dentro del conjunto de procesos del proyecto|
|[04b-Declaracion-Alcance](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/04b-Declaracion-Alcance)|Alcance, entregables y EDT/WBS|Permite conocer hitos clave en el desarrollo del proyecto, lo que facilita programar secciones de tiempo más manejables y calcular una línea base de costos más fundamentada|
|[04c-Modelo-Ciclo-Vida](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/04c-Modelo-Ciclo-Vida)|Modelo de ciclo de vida seleccionado y justificado|Da una orientación a cómo se debe distribuir el presupuesto y manejar los tiempos según el modelo de ciclo de vida elegido|
|[05a-Intro-Gestion-Riesgos](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-16/wiki/05a-Intro-Gestion-Riesgos)|Introducción a los riesgos del proyecto|Provee información que permite prever retrasos en el cronograma, gastos imprevistos y capacidad de trabajo|

## 2. Uso y adaptación de las normas.
### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1.3 (Proceso de Planificación del Proyecto)
La estimación de esfuerzos, cronograma y presupuesto hace parte del Proceso de Planeación de Proyecto, el cual tiene como objetivo desarrollar y producir planes de proyecto efectivos y factibles. Para este paso en particular nos interesa establecer cronogramas y recursos necesarios para la realización de tareas.

De la norma ISO/IEC/IEEE 12207:2017 se incluyeron las siguientes tareas y actividades que permitirán llevar a cabo este propósito.
|Actividad de 6.3.1.3|Decisión|Justificación|
|---|---|---|
|**a) Definir el proyecto:** (tareas a.1: Identificar objetivos y restricciones del proyecto, y a.5: Definir y mantener los procesos que se aplicarán al proyecto)|**Parcial**|Se adapta exclusivamente la identificación de objetivos, **restricciones** y procesos que afecten directamente costos y tiempos de ejecución del proyecto|
|**b) Plan de Proyecto y Gestión Técnica:** (tareas b.1: Definir y mantener un cronograma de proyecto basado en objetivos técnicos y de gestión y estimación de esfuerzos; b.2: Definir los criterios de logro para las puertas de decisión de cada etapa del ciclo de vida, las fechas de entrega y las principales dependencias de entradas y salidas externas; b.3: Definir los costos y planear un presupuesto; b.4: Definir roles, responsabilidades, rendición de cuentas y autoridades; b.5: Definir la infraestructura y servicios requeridos)|**Parcial**|Gestionan tiempos de entrega, duración, dependencia y secuencia de actividades, así como factores que influyen en los costos del proyecto|
|c) Activar el proyecto|**No aplica**|Da inicio a la ejecución del Plan de Proyecto, actividad que no abordamos en este curso|

### 2.2 Prácticas genéricas según la norma CMMI
| Práctica genérica | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|
| **GP 2.2 Planificar el proceso** | Definir cómo se ejecutará el proceso | En este caso usa el plan breve de la rúbrica del proyecto con pasos secuenciales y criterio de salida |
| **GP 2.3 Proveer recursos** | Disponer de los recursos para ejecutarlo | GitHub como sistema habilitante, tiempo de trabajo del equipo y documentos de referencia |
| **GP 2.4 Asignar responsabilidades** | Designar responsables | Los responsables (Rol o Persona) son caracterizados en la narrativa de implementación |
|**GP 2.5 Entrenar al personal**| Dotar al personal con las habilidades para cumplir a cabalidad las actividades del proyecto | Los integrantes del equipo llenan sus vacíos de conocimiento técnico necesarios para realizar ciertas actividades del Paso 6, como la curva S y el uso de la pestaña Project de GitHub |
| **GP 2.6 Administrar la configuración** | Controlar versiones y líneas base | Historial de la wiki y cronograma en Project; calculo de presupuesto y curva S |

Las prácticas genéricas que no se tomaron en cuenta para este paso son las siguientes: 
GP 2.1 (Establecer políticas organizacionales), GP 2.8 (Monitoreo y control de procesos), GP 2.9 (Evaluar adhesión objetivamente) y GP 2.10 (Revisar el estado con la alta gerencia), pues se relacionan principalmente con temas administrativos, organizacionales y de alta gerencia, que se salen del alcance del proyecto. Por otro lado, GP 2.7 (Identificar e involucrar a los interesados) no se toma en cuenta porque ya se realizó una evaluación sobre este punto en el paso 2, donde se identificaron los interesados para establecer sus necesidades y posteriormente levantar los requisitos del sistema.

### 2.3 Prácticas específicas según la norma CMMI
Actividades complementarias a la norma ISO/IEC/IEEE 12207:2017. Incluyen las actividades necesarias para estimar esfuerzos, costos y establecer el cronograma del proyecto.

|Objetivo/Práctica|Aplicación|
|---|---|
|**SG 1 Establecer estimaciones**|Aplica parcialmente|
|SP 1.1 Estimar el alcance del proyecto|No Aplica: Fuera del alcance de este paso, ya se realizó en el Paso 4|
|SP 1.2 Estimar atributos de las tareas y de los productos del proyecto|Aplica: Permite determinar tamaño y complejidad de tareas del proyecto|
|SP 1.3 Definir el ciclo de vida del proyecto|No Aplica: Fuera del alcance de este paso, ya se realizó en el Paso 4|
|SP 1.4 Estimar esfuerzo y costo del proyecto|Aplica: Es el núcleo de este paso, aquí se ejecutan las técnicas FPA y Planning Poker para cuantificar horas/hombre y costos directos del proyecto|
|**SG 2 Desarrollar el plan de proyecto**|Aplica parcialmente|
|SP 2.1 Establecer el cronograma y el presupuesto del proyecto|Aplica: Transforma las estimaciones de esfuerzo (SP 1.4) en una línea base de tiempo (ruta crítica/PERT) y dinero (Curva S)|
|SP 2.2 Identificar los riesgos del proyecto|No Aplica: Fuera del alcance de este paso, ya se realizó en el Paso 5|
|SP 2.3 Planificar la administración de datos del proyecto|No Aplica: No se hace un manejo de datos riguroso en este paso (o si?)|
|SP 2.4 Planificar recursos necesarios para el proyecto|Aplica: Permite definir los perfiles técnicos, roles y equipamiento necesarios para ejecutar las tareas estimadas en el cronograma|
|SP 2.5 Planificar la adquisición de conocimiento y habilidades|Aplica: Va de la mano con el entrenamiento del personal, donde se define cómo se van a adquirir esas habilidades faltantes y a través de qué medios|
|SP 2.6 Planificar la participación de los interesados en el proyecto|No Aplica: Fuera del alcance de este paso, ya se realizó en el Paso 2|
|SP 2.7 Establecer el plan del proyecto|Aplica parcialmente: Solo se establecen **algunos** elementos del plan de proyecto, pero formular todo el plan de proyecto ya se sale del alcance de este paso|
|**SG 3 Obtener el compromiso de los interesados acerca del plan de proyecto**|Aplica parcialmente|
|SP 3.1 Revisar todos los planes que puedan afectar al proyecto|No Aplica: Este paso no revisa riesgos ni posibles problemas externos que afecten al proyecto|
|SP 3.2 Ajustar el plan de proyecto para reflejar recursos estimados vs. disponibles|Aplica: Es indispensable para equilibrar la carga de trabajo y ajustar el alcance o las fechas según la disponibilidad real del equipo de la compañía|
|SP 3.3 Obtener compromisos respecto al plan|No Aplica: Esta práctica habla más de gestión del proyecto, tema que se sale del alcance|

## 3. Narración del proceso: Cómo se va a implementar
A continuación se profundiza en cómo se espera llevar a cabo el proceso de estimación de esfuerzos, cronograma y presupuesto dentro del flujo de trabajo del equipo, evidenciando la aplicación de las normas y prácticas previamente seleccionadas en cada etapa particular.

### 3.1 Institucionalización: planificación del proyecto, responsabilidades y recursos.
Como paso previo a la estimación de esfuerzos, Samuel redactó una sección en la wiki donde se identifican los insumos requeridos como base, los pasos a seguir y los elementos resultantes: Estimación de esfuerzo inicial y sus resultados, cronograma en la sección Project de GitHub y el presupuesto calculado con su respectiva Curva S (GP 2.2 Planificar el proceso). El equipo usó cómo recursos el repositorio de GitHub, Excel para el registro y cálculos de las técnicas de estimación y la construcción de la Curva S, los documentos guía del curso y el tiempo de trabajo de los integrantes (GP 2.3 Proveer recursos). Para ejecutar la técnica de Planning Poker, se repartieron roles a cada miembro del equipo: Product Owner que dirige la reunión; Desarrolladores que estiman. Cuando se tuvieron los resultados, el encargado de las estimaciones, Samuel, realizó los cálculos correspondientes de esfuerzo, estableció el cronograma y determinó el presupuesto del proyecto (GP 2.4 Asignar responsabilidades).

### 3.2 Preparación: Documentación e insumos de referencia.
Buscando dejar todo listo para el proceso de estimación, se proveen algunos elementos que facilitan su realización. En primer lugar, se aprovechó el repositorio de GitHub para documentar todos los procedimientos realizados y tener la información a la mano, de modo que todos los miembros del equipo puedan acceder a él (GP 2.6 Administrar la configuración). 
Asimismo, para realizar una estimación más precisa, informada y delimitada, se usaron como apoyo algunos documentos base construidos en pasos anteriores, como lo son la línea base de requisitos construida en el Paso 2, la definición de alcance y modelo de ciclo de vida del Paso 4, y los riesgos identificados en el Paso 5, dando cumplimiento a las actividades a.1 (Identificar objetivos y restricciones del proyecto) y a.5 (Definir y mantener los procesos que se aplicarán al proyecto) de la norma ISO/IEC/IEEE 12207:2017 en el proceso 6.3.1.3.

### 3.3 Estimación: Un primer acercamiento a cronograma y presupuesto
Una vez todo estaba a disposición del equipo, se pasó a realizar una sesión de la técnica Plannig Poker con todos los miembros. Para ello, a cada integrante del equipo se le asignó un rol y se comenzó a presentar, una por una, las historias de usuario definidas en el Paso 2, para que todos las evaluaran según su criterio (SP 1.2 Estimar atributos de las tareas y de los productos del proyecto); esto permitió determinar la complejidad de cada tarea a realizar según la capacidad técnica del equipo. Cuando se tuvieron los puntos estimados para cada historia de usuario, se sumaron para obtener un total, y se calculó la velocidad: cuantos puntos se podrían cubrir dentro del Sprint, suponiendo una duración de Sprint de 2 semanas.
Posteriormente, se definió un conjunto de funcionalidades posibles del sistema, clasificadas dentro de los 5 tipos de funciones del método FPA: EO, EI, EQ, ILF y EIF. A cada funcionalidad se le asignó un valor según su complejidad aproximada, de acuerdo con la experiencia del equipo; con estos valores, junto con los aspectos propuestos por el estándar, se calculó la cantidad de puntos de función del sistema y el esfuerzo estimado bajo algunos supuestos de productividad y jornada laboral. Con esto, se cumple el objetivo específico SG 1 (Establecer estimaciones) y la práctica específica SP 1.4 (Estimar esfuerzo y costo del proyecto) de la norma CMMI.

### 3.4 Formalización: Esfuerzo, cronograma y presupuestos establecidos
Posterior a las aproximaciones calculadas en la etapa anterior, se logran hacer los cálculos de duración estimada para cada técnica, obteniendo resultados similares: 4.7 meses según FPA y 4.9 meses para Planning Poker. Con base a estos tiempos, se estimaron los posibles costos considerando reserva de contingencia y de gestión, según lo requirieran los riesgos y servicios externos que se usarán en el proyecto. Con el apoyo de la curva S, se tiene una referencia con la que comparar el costo estimado con el que realmente se está gastando durante la ejecución del proyecto (SP 3.2 Ajustar el plan de proyecto para reflejar recursos estimados vs. disponibles). Por último, haciendo uso de la técnica PERT, Samuel estimó las duraciones de las actividades del EDT establecidas en el paso 4 y las asignó en la pestaña Project de GitHub para generar el diagrama de Gantt (Proceso 6.3.1.3, actividad b, tareas b.1: Definir y mantener un cronograma de proyecto basado en objetivos técnicos y de gestión y estimación de esfuerzos; b.2: Definir los criterios de logro para las puertas de decisión de cada etapa del ciclo de vida, las fechas de entrega y las principales dependencias de entradas y salidas externas; b.3: Definir los costos y planear un presupuesto y práctica SP 2.1 Establecer el cronograma y el presupuesto del proyecto, de CMMI). Para completar este apartado en particular, Samuel buscó información para construir la curva S, realizar los cálculos del presupuesto y manejar adecuadamente la pestaña Project de GitHub para la construcción del cronograma, usando como fuentes los recursos de la asignatura, asesoría con el monitor, tutoriales de YouTube y consultas a la Inteligencia Artificial (GP 2.5 Entrenar al personal y SP 2.5 Planificar la adquisición de conocimiento y habilidades).

### 3.5 Resultados
Al final del proceso, se tuvo como resultado la estimación de esfuerzo con las técnicas FPA y Planning Poker de donde se sacó una duración estimada, el cronograma en forma de diagrama Gantt en la pestaña Project y una estimación de presupuesto con su revisión mes a mes a través de la curva S. Esta información servirá como insumo para el Paso 8 en la consolidación del PMP. Así, se da cumplimiento a la practica SP 2.7 (Establecer el plan del proyecto) en su apartado de estimaciones del proyecto.

---

## Estimación de esfuerzos (FPA + Planning Poker)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | 4,72 meses | Para el cálculo se tomaron como supuestos una productividad de 15 horas/PF, 160 horas de jornada mensual y un equipo de 5 personas |
| Planning Poker | 4,95 meses | Se suponen Sprints de 2 semanas, con un aproximado de 17 puntos cubiertos por sprint (velocidad) |

<!-- Arrastra aquí el archivo de Excel con el detalle completo -->
[Tecnicas FPA y PP.xlsx](https://github.com/user-attachments/files/36298472/Tecnicas.FPA.y.PP.xlsx)
---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
  