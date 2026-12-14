# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo, y se documenta directamente en esta página. El resultado del ciclo queda a criterio del equipo: un ciclo que no alcanza la meta también es válido.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** Gestión de Riesgos ([[E2-03d-KPI-Gestion-Riesgos]]). Se eligió porque este proceso cubre el 100 % de los 16 riesgos identificados del proyecto (`[RSG-01]` a `[RSG-16]`), incluyendo los cinco riesgos críticos que amenazan directamente la ruta crítica, la calidad accesible y la reserva de contingencia del presupuesto ($22.061.403 COP). Si el monitoreo y tratamiento de riesgos falla durante la ejecución, los problemas técnicos y de validación se materializan sin contención.
- **Momento del cronograma en que ocurre:** Cierre de la actividad `[ACT-13]` — Iteración 2: Integración hardware Braille (Louis/BRLTTY) y navegación (Semana 14, día hábil 67, perteneciente al Hito `1.4 Desarrollo e Implementación Modular`), justo en la revisión periódica de disparadores previa al inicio de la Iteración 3 (`[ACT-14]`) y de las pruebas de integración (`[ACT-15]`) y latencia (`[ACT-16]`).
- **KPI que cruzó su umbral de alerta:** KPI-1: Tasa de cumplimiento oportuno de acciones de mitigación de riesgos críticos y altos (definido en [[E2-03d-KPI-Gestion-Riesgos]]).
- **Qué pasó:** Al realizar la revisión de cierre de `[ACT-13]` en el tablero *Registro de Riesgos* de GitHub Projects, el equipo detectó que, de las 10 acciones preventivas de mitigación programadas para vencerse antes de este punto (correspondientes a los riesgos críticos y altos activos, entre ellos la gestión de convenios para pruebas con usuarios con discapacidad visual `[RSG-07]` y las pruebas tempranas de flujo continuo para la latencia de lectura `[RSG-03]`), únicamente 4 se habían ejecutado dentro del plazo acordado. Las 6 restantes seguían en estado *En progreso* o *Pendiente* sin actualización en sus *issues*.
- **Valor observado del KPI (línea base del ciclo):** 40% (4 de 10 acciones de mitigación ejecutadas a tiempo).
- **Umbral de alerta del KPI:** Menor al 75% (la meta definida para el proceso es mayor o igual al 90%).
- **Por qué es una señal real de desviación y no una variación normal:** En un proyecto de software asistivo como **ScreenReader**, donde un fallo de lectura deja al usuario sin canal alterno de verificación, el retraso simultáneo en el 60% de las mitigaciones compromete directamente la ruta crítica. Postergar los contactos con instituciones aliadas (`[RSG-07]`) impide contar con participantes reales en las pruebas de usabilidad (`[ACT-18]`), y retrasar las pruebas de rendimiento temprano (`[RSG-03]`) traslada la detección de cuellos de botella a las pruebas de estrés (`[ACT-16]`), donde corregir la arquitectura resulta mucho más costoso. No es un atraso aislado de una tarea menor, sino un incumplimiento sistémico de la política de respuesta obligatoria definida para riesgos con severidad mayor o igual a 10.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

<img width="1800" height="900" alt="ishikawa-pdca" src="https://github.com/user-attachments/assets/c431beb6-3636-45d2-8b92-4e7b9b59f541" />

El diagrama tiene el efecto (KPI-1 = 40 %) en la cabeza y las cuatro categorías: personas, proceso y herramientas (las tres mínimas que pide la rúbrica) más entorno/externos. Las dos causas marcadas con ★ son las que se analizan con los 5 porqués. Cada causa se explica en la tabla siguiente.

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Priorización exclusiva de entregables de código sobre tareas de gestión | Los integrantes del equipo concentran su tiempo disponible en el desarrollo de funcionalidades (OCR, TTS, integración Braille) y dejan las tareas preventivas de riesgo como trabajo secundario para el final de cada iteración. |
| Personas | Falta de hábito para reportar avances en los *issues* de riesgo | Aunque cada riesgo tiene un responsable asignado en GitHub, no existe una rutina semanal para registrar bloqueos o avances parciales antes de la fecha límite. |
| Proceso | Revisión de disparadores demasiado espaciada (solo al cierre de iteración) | La estrategia de [[05a-Intro-Gestion-Riesgos]] (sección 3.2) pide revisión **semanal** de los riesgos críticos, pero la caracterización operativa del proceso ([[07e-Proceso-Gestion-Riesgos]], sección 4.3) solo programó la revisión de disparadores al cierre de cada hito, y eso fue lo que el equipo ejecutó. Cuando una actividad dura entre 3 y 4 semanas (como `[ACT-13]`), los retrasos se descubren cuando la fecha de mitigación ya venció. |
| Proceso | Acciones de mitigación formuladas como tareas grandes sin subtareas ni criterios de avance | Varios planes de mitigación (como gestionar convenios institucionales) se registraron como un único bloque de trabajo en el *issue*, dificultando estimar su esfuerzo real dentro de la planeación semanal. |
| Herramientas | Ausencia de recordatorios automáticos de fechas límite en GitHub Projects | El tablero *Registro de Riesgos* almacena la fecha objetivo de cada mitigación, pero no genera notificaciones proactivas cuando una acción está próxima a vencer. |
| Herramientas | Desconexión entre el tablero de riesgos y el tablero diario de desarrollo | Los integrantes revisan a diario el tablero de tareas técnicas de la iteración, pero rara vez abren la vista de *Registro de Riesgos*, perdiendo visibilidad sobre sus responsabilidades preventivas. |
| Entorno / Externos | Tiempos de respuesta institucionales no contemplados en la planeación | Acciones que dependen de actores externos (como solicitar espacios de prueba en instituciones educativas para usuarios con discapacidad visual) requieren trámites administrativos más largos que una tarea interna de desarrollo. |

### 1.2 Cinco porqués

Causa o causas seleccionadas del Ishikawa: *Revisión de disparadores demasiado espaciada (solo al cierre de iteración)* y *desconexión entre el tablero de riesgos y el tablero diario de desarrollo*.

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué el 60% de las acciones de mitigación llegaron vencidas al cierre de `[ACT-13]` sin que el equipo reaccionara antes? | Porque nadie advirtió que las tareas estaban estancadas hasta que se realizó la auditoría formal de riesgos al finalizar la iteración. |
| 2 | ¿Por qué nadie advirtió durante las semanas de la iteración que esas acciones estaban estancadas? | Porque los responsables solo revisaban el tablero de tareas de desarrollo diario y no consultaban la vista separada de *Registro de Riesgos*. |
| 3 | ¿Por qué las acciones de mitigación no aparecían en el flujo diario de trabajo de cada responsable? | Porque en la definición del proceso ([[07e-Proceso-Gestion-Riesgos]], sección 4.3) los riesgos se gestionan únicamente en su propia vista de proyecto, sin vincular sus acciones preventivas al backlog activo de trabajo semanal. |
| 4 | ¿Por qué no se cumplió la revisión semanal de riesgos críticos que ya pedía la estrategia de [[05a-Intro-Gestion-Riesgos]]? | Porque esa regla quedó escrita como política, pero al operar el proceso en [[07e-Proceso-Gestion-Riesgos]] solo se programó la auditoría por hito: no se definió **quién**, **cuándo** ni **en qué espacio** se haría la revisión semanal, así que en la práctica nunca ocurrió. |
| 5 | ¿Por qué no se definió ese mecanismo operativo al caracterizar el proceso? | Porque el equipo asumió que, con los riesgos registrados y con responsable en su propia vista, el seguimiento ocurriría solo; no previó que las mitigaciones competirían por tiempo con las tareas de programación. Faltó una **regla operativa** (que el equipo sí controla) que pusiera las mitigaciones próximas a vencer en el tablero activo y fijara un espacio semanal para revisarlas. |

### 1.3 Hipótesis de causa raíz

La desviación en el cumplimiento oportuno de las acciones de mitigación se debe a una **falla de integración operativa entre el proceso de Gestión de Riesgos y la ejecución semanal del desarrollo**: la revisión semanal de riesgos críticos estaba definida como política en [[05a-Intro-Gestion-Riesgos]], pero nunca se convirtió en una rutina con responsable, momento y herramienta; al mantener las mitigaciones aisladas en la vista de *Registro de Riesgos* y auditarlas únicamente al cierre de cada iteración o hito, las tareas preventivas pierden visibilidad diaria y compiten en desventaja contra las tareas de programación. Se plantea la hipótesis de que **si se integran las acciones de mitigación próximas a vencer como elementos visibles en el tablero activo de trabajo y se instaura un chequeo breve de 10 minutos en la reunión semanal de seguimiento**, el equipo detectará bloqueos a tiempo y elevará el cumplimiento oportuno por encima de la meta del 90%.

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| **1. Vincular mitigaciones al tablero activo:** Crear subtareas o tarjetas enlazadas en el tablero activo de trabajo para todas las acciones de mitigación de riesgos críticos y altos con vencimiento en las próximas 3 semanas, asignando responsable y fecha límite visible. | Santiago Castro (Líder de Gestión de Riesgos) | Día 2 de la Semana 15 (inicio de `[ACT-14]`) |
| **2. Desglosar mitigaciones complejas en pasos verificables:** Dividir las acciones que dependen de terceros (por ejemplo, gestión de usuarios con discapacidad visual en `[RSG-07]`) en hitos pequeños (1. envío de solicitud, 2. confirmación de fecha, 3. preparación de protocolo) para evitar bloqueos silenciosos. | Responsables de cada riesgo (`[RSG-01]` a `[RSG-16]`) | Día 4 de la Semana 15 (dentro de `[ACT-14]`) |
| **3. Instaurar bloque de revisión de riesgos de 10 minutos en la reunión semanal:** Incluir como punto fijo en la reunión semanal del equipo la revisión de las acciones de mitigación con vencimiento en los próximos 7 días para reasignar apoyo si alguna está bloqueada. | Todos los integrantes (modera el Líder de Gestión de Riesgos) | Semanalmente durante las Semanas 15 a 17 (ejecución de `[ACT-14]` y `[ACT-15]`) |
| **4. Activar etiqueta visual de urgencia en GitHub:** Crear la etiqueta `riesgo: vence-pronto` y aplicarla cada lunes a los *issues* cuya acción preventiva venza dentro de esa semana. | Santiago Castro | Lunes de cada semana (Semanas 15 a 17) |

- **Valor del KPI que se espera alcanzar:** Mayor o igual al 90% de cumplimiento oportuno de acciones de mitigación de riesgos críticos y altos al cierre de `[ACT-14]` (Semana 17, día hábil 82), antes de iniciar las pruebas de estrés y latencia (`[ACT-16]`) y las pruebas de usabilidad con usuarios finales (`[ACT-18]`).

## 2. Hacer

El plan de acción se ejecutó como **piloto controlado durante las tres semanas de ejecución de `[ACT-14]` — Iteración 3: Motor de contextualización IA y feedback** (Semanas 15 a 17, previo al inicio de `[ACT-16]` — Pruebas de estrés y latencia), aplicando las medidas sobre las 8 acciones de mitigación de riesgos críticos y altos programadas para ese periodo:

1. **Integración en el tablero y etiquetado:** En los primeros dos días de la Semana 15, se vincularon las 8 acciones preventivas al tablero activo de desarrollo y se aplicó la etiqueta `riesgo: vence-pronto` a las que vencían en la semana en curso. Esto hizo que cada integrante viera sus tareas de mitigación junto a sus tareas de código.
2. **Desglose de tareas externas:** La acción asociada a `[RSG-07]` (conseguir usuarios con discapacidad visual para validación en `[ACT-18]`) se dividió en tres pasos concretos con fechas intermedias.
3. **Seguimiento semanal:** En las tres reuniones semanales (Semanas 15, 16 y 17) se dedicaron los primeros 10 minutos a revisar el estado de esas 8 acciones.
4. **Desviaciones ocurridas durante la ejecución:** Durante la Semana 16, una de las acciones (la validación temprana de tiempos de respuesta en documentos escaneados pesados para `[RSG-01]` y `[RSG-03]`) sufrió un retraso de 2 días porque el entorno de pruebas local tuvo conflictos con las dependencias de OCR. Sin embargo, gracias al chequeo semanal, el bloqueo se detectó el miércoles antes del vencimiento del viernes y otro compañero apoyó con la configuración del entorno, logrando cerrar la mitigación a tiempo.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| 40% (4 de 10 acciones a tiempo) | Mayor o igual al 90% | 87,5% (7 de 8 acciones a tiempo) |

- **Comparación con la línea base y con la meta:** El indicador mejoró significativamente respecto a la línea base, pasando de un 40% a un 87,5% (+47,5 puntos porcentuales) y superando con holgura el umbral de alerta (menor al 75%). No obstante, quedó 2,5 puntos porcentuales por debajo de la meta ideal (mayor o igual al 90%) debido a que 1 de las 8 acciones (la firma formal del acuerdo de colaboración con una de las dos instituciones aliadas para `[RSG-07]`) se cerró dos días después de la fecha prevista por trámites administrativos internos de la institución externa, aunque la primera institución sí confirmó a tiempo.
- **¿Se confirma la hipótesis?** **Sí, se confirma parcialmente con alta efectividad.** Integrar las mitigaciones al tablero diario de trabajo y revisarlas semanalmente eliminó los retrasos internos del equipo (7 de 7 acciones bajo control directo del equipo se cumplieron a tiempo, equivalente al 100% de las tareas internas). El único incumplimiento residual provino de un tiempo de respuesta administrativo externo que no se había holgado suficientemente al estimar el plazo.

## 4. Actuar

Aunque el resultado (87,5%) quedó ligeramente por debajo de la meta del 90% por un factor externo puntual, la mejora de +47,5 puntos porcentuales demuestra que el cambio operativo funciona y saca al proceso de la zona de alerta. Por ello, **se estandarizan las prácticas exitosas** en el proceso del equipo y se incorpora una regla de holgura para dependencias externas:

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| **Caracterización de Gestión de Riesgos** ([[07e-Proceso-Gestion-Riesgos]], sección 4.3) | Se actualiza la frecuencia de monitoreo operativo: además de la auditoría formal al cierre de cada hito o iteración, se establece como obligatorio el seguimiento semanal de acciones preventivas próximas a vencer. |
| **Plan de Gestión del Proyecto — PMP** ([[08a-PMP]], sección 4.3 Gestión de riesgos, versión 2.0) | Se incorpora la regla de que toda acción de mitigación de riesgo crítico o alto con vencimiento dentro del horizonte de las próximas 3 semanas debe reflejarse como tarjeta vinculada en el tablero activo de trabajo. |
| **Práctica de gestión del equipo (Reunión semanal y tablero GitHub Projects)** | Se estandariza el bloque fijo de 10 minutos de revisión de riesgos en la reunión semanal y el uso de la etiqueta `riesgo: vence-pronto` cada lunes. Asimismo, se establece una regla de estimación: toda acción de mitigación que dependa de terceros externos debe incluir al menos 5 días hábiles de holgura adicional en su fecha límite. |

### 4.1 Lección aprendida (la meta no se alcanzó del todo)

El resultado (87,5 %) sacó al proceso de la zona de alerta, pero **no alcanzó la meta del 90 %**. Por eso, además de estandarizar lo que funcionó, se registra la lección aprendida:

- **Lección aprendida:** las acciones de mitigación que dependen de terceros (instituciones aliadas para `[RSG-07]`) no se pueden planificar con los mismos plazos que una tarea interna. Una política escrita (la revisión semanal de [[05a-Intro-Gestion-Riesgos]]) no sirve si no tiene responsable, momento y herramienta definidos.
- **Dónde queda registrada:** en el acta de la retrospectiva de cierre de `[ACT-14]` (práctica PC-04 de [[E2-05a-Practicas-Mejora-Continua]]) y en esta página.

### 4.2 Siguiente ciclo propuesto (no se simula)

| Elemento | Propuesta |
|---|---|
| **Problema** | Las mitigaciones que dependen de terceros siguen siendo la única fuente de incumplimiento de KPI-1 (1 de 8 acciones). |
| **Línea base** | 87,5 % (resultado de este ciclo). |
| **Hipótesis a probar** | Si las mitigaciones externas se inician con al menos 5 días hábiles de holgura y con una fecha intermedia de confirmación del tercero, KPI-1 llegará a ≥ 90 % sin depender de la suerte. |
| **Acciones** | Aplicar la regla de holgura de 5 días hábiles a todas las mitigaciones con dependencia externa; crear una fecha de "confirmación del tercero" a mitad del plazo; si el tercero no confirma en esa fecha, activar de inmediato el plan de contingencia (por ejemplo, la segunda institución aliada para `[RSG-07]`). |
| **Cuándo** | Durante `[ACT-16]` y `[ACT-18]`, que es donde se concentran las dependencias externas (usuarios para las pruebas). |
| **Cómo se verifica** | Medir KPI-1 de [[E2-03d-KPI-Gestion-Riesgos]] al cierre de `[ACT-18]` y compararlo con la línea base de 87,5 % y con la meta del 90 %. |

<!-- Revisado  ✅ -->

<!-- Revisión completa -->

<!-- Revisión  Correcta Juan José -->  