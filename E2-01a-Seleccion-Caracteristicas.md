# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Seleccione **como mínimo tres (3)** de las ocho características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes. Cuando la justificación se apoye en un RNF, escriba su número precedido de `#`.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
| --- | --- | --- | --- |
| Adecuación funcional | Sí | El modelo verbal extendido (`01-Extension-Modelo-Verbal`) exige que la contextualización previa por IA sea fiel al contenido original sin incorporar información inexistente (no alucinación) y que los flujos de carga, lectura vocal, navegación y salida Braille cumplan su propósito de acceso autónomo. Aunque la Entrega 1 no registró RNF bajo esta característica, resulta indispensable incluirla para recoger estas necesidades implícitas de exactitud documental y pertinencia funcional sin alterar la línea base. | `[CAR-01]` |
| Eficiencia de desempeño | Sí | En un lector de pantalla para personas con discapacidad visual, cualquier retardo rompe la orientación auditiva o táctil del usuario. Está motivada directamente por `#63` (`[RNF-01]`, carga e inicio de lectura <= 2 s en >= 99,5 %), `#64` (`[RNF-02]`, contextualización IA < 3 s sin bloqueo), `#65` (`[RNF-03]`, latencia Braille < 2 s en >= 99,5 %) y `#66` (`[RNF-04]`, fluidez de navegación <= 250 ms). | `[CAR-02]` |
| Compatibilidad | Sí | El dominio exige operación multiplataforma (Windows, macOS, Android, iOS) e integración directa con periféricos físicos Braille vía `Liblouis` y `BRLTTY` (USB/Bluetooth). Se respalda en `#73` (`[RNF-11]`) y `#74` (`[RNF-12]`), además de la necesidad implícita de coexistir sin conflictos de foco o doble locución con lectores de pantalla nativos del sistema operativo (NVDA, VoiceOver, TalkBack). | `[CAR-05]` |
| Usabilidad | Sí | Es el atributo central de la tecnología asistiva, orientado a usuarios con discapacidad visual y sordoceguera que operan sin apoyo visual. Se sustenta en `#67` (`[RNF-05]`, diferenciación sonora entre alertas y texto narrado), `#68` (`[RNF-06]`, puntaje SUS > 68 y satisfacción > 85 %) y `#69` (`[RNF-07]`, cumplimiento del 100 % de WCAG 2.1 Nivel AA y tasa de finalización >= 90 %). | `[CAR-03]` |
| Fiabilidad | Sí | La pérdida de foco de lectura o un cierre inesperado ante un archivo corrupto o la desconexión física de una línea Braille deja al usuario sin canal alterno para retomar la información. Se fundamenta en `#70` (`[RNF-08]`, disponibilidad >= 99,5 %), `#71` (`[RNF-09]`, 0 % cierres inesperados y 100 % recuperación de posición) y `#72` (`[RNF-10]`, estabilidad bajo pruebas de estrés). | `[CAR-04]` |
| Seguridad | No | Aunque `#75` (`[RNF-13]`) y `#76` (`[RNF-14]`) exigen cifrado TLS/AES-256, eliminación de caché temporal y autenticación administrativa, Screen Reader procesa documentos efímeramente sin almacenar historiales médicos, datos bancarios ni pasarelas de pago (excluidas en `04b`). Se excluye del conjunto GQM priorizado en esta fase para concentrar el plan de medición en los atributos críticos de accesibilidad e interacción en tiempo real, manteniéndose la seguridad como verificación técnica de configuración. | N/A |
| Mantenibilidad | No | Si bien `#77` (`[RNF-15]`, arquitectura modular y cobertura unitaria >= 80 %) y `#78` (`[RNF-16]`, actualizaciones sin interrupción) respaldan la evolución del sistema, el plan de calidad de producto prioriza los atributos perceptibles en operación por el usuario con discapacidad visual y el hardware Braille. La modularidad y el despliegue de parches se controlan en la calidad interna de ingeniería y procesos de Mantenimiento. | N/A |
| Portabilidad | No | No existen RNF específicos de capacidad de instalación o reemplazo en la Entrega 1. La cobertura en múltiples plataformas (smartphones, tabletas y PC definidas en `#73` `[RNF-11]`) se aborda directamente desde Compatibilidad (`[CAR-05]`) y en la definición de escenarios multiplataforma de Calidad en Uso (Paso 2), evitando duplicar características sin RNF propios. | N/A |

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.

<!-- Revisión completa -->

<!-- Revisión  Correcta Juan José -->  