# Paso 8.3 — Contrato

_Seguir la forma y estructura explicada en clase. Adaptar cláusulas de
alcance, penalizaciones y entregables a los riesgos y dominio ya
identificados (no dejarlo genérico — eso es lo que distingue el nivel
Sobresaliente/Excelente en la matriz de niveles)._

## Cláusulas

_(desarrollar según lo visto en clase)_
# Paso 8.3 — Contrato de Prestación de Servicios de Desarrollo de Software

**CONTRATO DE DESARROLLO DE SOFTWARE Y LICENCIAMIENTO DE SOLUCIÓN ASISTIVA N.º SR-2026-01**

Entre los suscritos, a saber:
1. **EL CONTRATANTE:** **Red de Instituciones Educativas y Bibliotecas Inclusivas / Comité Evaluador del Proyecto ScreenReader**, entidad representada para efectos del presente acuerdo por el **Comité Evaluador de Calidad de Software (UNAL)**, quien en adelante se denominará **EL CONTRATANTE**; y
2. **EL CONTRATISTA:** **Consultora Grupo 16 — Ingeniería de Software Accesible**, equipo integrado por **Santiago Castro Herrera**, **Samuel [Apellido]**, **Daniel [Apellido]**, **Santiago [Apellido 2]** y **Juan José [Apellido]**, quienes actúan de manera conjunta y solidaria y en adelante se denominarán **EL CONTRATISTA**;

Hemos acordado celebrar el presente **Contrato de Desarrollo de Software**, previas las siguientes consideraciones:
* Que **EL CONTRATANTE** requiere una solución tecnológica multiplataforma que elimine las barreras de acceso a la información digital para personas con discapacidad visual y sordoceguera.
* Que **EL CONTRATISTA** cuenta con la capacidad técnica, metodológica y normativa (bajo los estándares ISO/IEC/IEEE 12207:2017, ISO/IEC/IEEE 29148, CMMI Nivel 2 y WCAG 2.1 Nivel AA) para diseñar, construir, verificar y validar la plataforma **ScreenReader**.

El presente contrato se regirá por las siguientes cláusulas:

---

### CLÁUSULA PRIMERA — OBJETO DEL CONTRATO
**EL CONTRATISTA** se obliga para con **EL CONTRATANTE** a diseñar, desarrollar, integrar, verificar y validar el sistema de software denominado **ScreenReader**, una aplicación multiplataforma (PC, smartphone y tableta) desarrollada en Python 3.x destinada a permitir que personas con discapacidad visual y sordoceguera accedan de forma autónoma a documentos digitales (PDF, Word y HTML) y páginas web mediante lectura en voz alta en tiempo real, comandos de voz, contextualización previa por Inteligencia Artificial y sincronización bidireccional con dispositivos físicos de línea Braille.

---

### CLÁUSULA SEGUNDA — ALCANCE TÉCNICO Y EXCLUSIONES
**2.1 Alcance incluido:** El desarrollo comprende íntegramente los siete (7) módulos funcionales aprobados en la línea base de requisitos (`38 RF` y `16 RNF`):
1. **Módulo 01 — Carga de documentos:** Extracción y procesamiento de archivos PDF, Word (`.docx`) y HTML con retroalimentación verbal de progreso y manejo accesible de errores.
2. **Módulo 02 — Lectura en tiempo real:** Reconocimiento de estructura jerárquica (títulos, párrafos, enlaces) y síntesis de voz natural (TTS).
3. **Módulo 03 — Controles de navegación:** Pausa, reanudación, avance y retroceso por párrafos, secciones o páginas mediante comandos de voz y controles táctiles/teclado accesibles.
4. **Módulo 04 — Gestión de usuarios y soporte:** Panel administrativo para gestión de cuentas, verificación automática de accesibilidad documental y atención de tickets de soporte.
5. **Módulo 05 — Actualización del sistema:** Canal accesible de retroalimentación de usuarios e instalación de parches en segundo plano sin interrumpir sesiones activas.
6. **Módulo 06 — Compatibilidad con Líneas Braille:** Detección automática vía USB/Bluetooth mediante controlador `BRLTTY` y traducción en tiempo real con `Liblouis`/`louis`, permitiendo lectura silenciosa y navegación mediante los botones físicos del periférico sin pérdida de posición al conectar o desconectar.
7. **Módulo 07 — Generación automática de contextualización previa:** Síntesis introductoria generada mediante PLN/IA antes de la lectura completa, con opción de omisión o recuperación por comando de voz.

**2.2 Exclusiones explícitas (Fuera de alcance):** No forman parte de este contrato: (a) herramientas de edición o modificación del contenido original de los documentos; (b) conversión táctil de gráficos 3D o diagramas complejos; (c) fabricación o suministro físico de dispositivos de línea Braille; (d) módulos de cobro, suscripción o pasarelas de pago; y (e) operación y soporte continuo posterior a la entrega final.

**2.3 Control de cambios (*Scope Creep*):** Cualquier solicitud de modificación o nueva funcionalidad fuera de la línea base aprobada (`[RSG-11]`) deberá tramitarse mediante solicitud escrita de cambio, evaluando su impacto en costo y plazo antes de su ejecución.

---

### CLÁUSULA TERCERA — ENTREGABLES Y CRITERIOS DE ACEPTACIÓN
**EL CONTRATISTA** hará entrega formal de los siguientes productos verificables en el repositorio institucional de GitHub y entornos piloto:
1. **Línea Base de Ingeniería y Gestión:** Especificación de Requisitos (38 RF, 16 RNF e interfaces), Mapa de Procesos (ISO 12207), Declaración de Alcance y EDT, Registro de Riesgos (16 riesgos), Estimación (FPA/Planning Poker), Cronograma PERT, Presupuesto con Curva S y Plan de Gestión del Proyecto (ISO 16326).
2. **Código Fuente y Binarios Ejecutables:** Repositorio versionado en Python 3.x con arquitectura modular (`[RNF-15]`), pruebas unitarias y de integración documentadas.
3. **Manuales Accesibles:** Guías de usuario final (en formato textual estructurado y audio) y manual técnico de administración.
4. **Informes de Verificación y Validación:** Evidencia objetiva de pruebas de rendimiento/estrés y acta de validación con al menos cinco (5) usuarios finales reales con discapacidad visual (`[RSG-07]`).

---

### CLÁUSULA CUARTA — ACUERDOS DE NIVEL DE SERVICIO (SLA) Y CALIDAD ACCESIBLE
Para la aceptación definitiva del software, **EL CONTRATISTA** garantiza el cumplimiento de los siguientes umbrales técnicos no negociables:
1. **Latencia de carga y lectura (`[RNF-01]` y `[RNF-03]`):** El inicio de narración en voz alta y la transmisión táctil hacia la línea Braille deberá ocurrir en un tiempo máximo de **dos (2) segundos** en al menos el **$99,5\%$** de las operaciones (documentos de hasta 50 páginas), resolviendo de manera vinculante cualquier ambigüedad previa de medición (`[RSG-14]`).
2. **Latencia de contextualización IA (`[RNF-02]`):** La generación de la introducción previa por IA deberá completarse en menos de **tres (3) segundos** sin bloquear la interfaz ni impedir su omisión inmediata por el usuario.
3. **Disponibilidad y tolerancia a fallos (`[RNF-08]` y `[RNF-09]`):** Disponibilidad operativa mínima del **$99,5\%$** y cero ($0$) cierres inesperados ante archivos corruptos o desconexiones súbitas de periféricos Braille, garantizando la persistencia exacta del punto de lectura.
4. **Usabilidad y accesibilidad (`[RNF-06]`):** Cumplimiento del **$100\%$** de las pautas **WCAG 2.1 Nivel AA**, obtención de un puntaje superior a **68 puntos** en la escala *System Usability Scale* (SUS) y un índice de satisfacción superior al **$85\%$** en las pruebas de validación con usuarios finales.

---

### CLÁUSULA QUINTA — PLAZO DE EJECUCIÓN E HITOS
El plazo total de ejecución del presente contrato será de **seis (6) meses calendario** contados a partir de la firma del acta de inicio (con una duración técnica estimada de **4,7 a 4,9 meses** según triangulación FPA/Planning Poker y una holgura de gestión de un mes para contingencias y validación en campo), estructurado en los siguientes hitos:
* **Hito 1 (Mes 1):** Aprobación de línea base de requisitos, arquitectura modular y plan de gestión.
* **Hito 2 (Mes 2):** Entrega de Iteración 1 (módulos de carga PDF/Word/HTML y lectura TTS).
* **Hito 3 (Mes 3):** Entrega de Iteración 2 (integración hardware Braille vía `BRLTTY`/`louis` y navegación).
* **Hito 4 (Mes 4):** Entrega de Iteración 3 (contextualización previa por IA y actualizaciones en segundo plano).
* **Hito 5 (Mes 5 — fin de mes 6):** Verificación de estrés, validación con usuarios reales con discapacidad visual y entrega final.

---

### CLÁUSULA SEXTA — VALOR DEL CONTRATO Y FORMA DE PAGO
El valor total del presente contrato asciende a la suma de **NOVENTA Y OCHO MILLONES SETECIENTOS NOVENTA Y TRES MIL CUATROCIENTOS TRES PESOS M/CTE ($98.793.403,0 COP)**, discriminados así:
* **Costo Base del Proyecto:** Setenta y seis millones setecientos treinta y dos mil pesos ($76.732.000,0 COP), correspondientes a talento humano, infraestructura, licencias/APIs y pruebas.
* **Reserva de Contingencia:** Veintidós millones sesenta y un mil cuatrocientos tres pesos ($22.061.403,0 COP), destinada exclusivamente a cubrir la materialización de riesgos técnicos y operativos identificados (`[RSG-01]`, `[RSG-03]`, `[RSG-07]`, `[RSG-12]`), la cual solo podrá desembolsarse previa justificación técnica y aprobación de **EL CONTRATANTE**.

Los pagos se realizarán contra entrega y aprobación de hitos verificables conforme a la Curva S aprobada: $15\%$ a la aprobación del Hito 1; $20\%$ contra Hito 2; $25\%$ contra Hito 3; $20\%$ contra Hito 4; y el $20\%$ restante contra firma del Acta de Aceptación Final (Hito 5).

---

### CLÁUSULA SÉPTIMA — CONFIDENCIALIDAD, PRIVACIDAD Y PROTECCIÓN DE DATOS
En atención al riesgo crítico de exposición de información sensible (`[RSG-08]`) y al requisito `[RNF-13]`:
1. **Procesamiento efímero y cifrado:** Todos los documentos cargados por los usuarios durante las pruebas o en operación serán procesados bajo cifrado en tránsito (TLS 1.3) y almacenamiento temporal encriptado, eliminándose automáticamente al finalizar la sesión de lectura sin retención no autorizada.
2. **Protección de datos sensibles:** **EL CONTRATISTA** cumplirá estrictamente la Ley 1581 de 2012 (Habeas Data en Colombia) respecto a los datos personales y de condición de discapacidad de los participantes en las pruebas de validación, garantizando su anonimización en los informes públicos.

---

### CLÁUSULA OCTAVA — PROPIEDAD INTELECTUAL Y LICENCIAMIENTO DE TERCEROS
1. **Titularidad:** Los derechos patrimoniales sobre el código fuente específico desarrollado para **ScreenReader**, su arquitectura y documentación pertenecerán a **EL CONTRATANTE** una vez pagado el valor total del contrato, conservando **EL CONTRATISTA** los derechos morales de autoría.
2. **Cumplimiento de licencias (`[RSG-10]`):** **EL CONTRATISTA** garantiza que todas las librerías de código abierto integradas (`pypdf`, `python-docx`, `BeautifulSoup`, `spaCy`, `Liblouis`, `BRLTTY`, `Vosk`) y APIs comerciales (Amazon Polly / LLM) se utilizan respetando íntegramente sus licencias (MIT, BSD, Apache 2.0, LGPL), manteniendo a **EL CONTRATANTE** indemne frente a reclamaciones de terceros.

---

### CLÁUSULA NOVENA — GESTIÓN DE RIESGOS Y PENALIZACIONES POR INCUMPLIMIENTO
**9.1 Penalizaciones específicas vinculadas a riesgos críticos:**
* **Incumplimiento de latencia (`[RSG-03]`):** Si en las pruebas de estrés el sistema supera los $2\text{ segundos}$ en inicio de lectura/Braille en más del $0,5\%$ de las ejecuciones o los $3\text{ segundos}$ en contextualización IA, **EL CONTRATISTA** dispondrá de diez (10) días hábiles para optimizar el motor sin costo adicional; vencido dicho plazo, se aplicará una multa del **$0,5\%$ del valor base por cada semana de retraso**, hasta un tope del $10\%$.
* **Incumplimiento de usabilidad accesible (`[RSG-15]`):** Si en la validación con usuarios con discapacidad visual el sistema obtiene un puntaje SUS $\le 68$ o satisfacción $\le 85\%$, **EL CONTRATISTA** deberá ejecutar a su propio costo un ciclo de remediación UX accesible antes de habilitar el pago del Hito 5.
* **Fallas de continuidad o disponibilidad (`[RSG-09]` y `[RSG-16]`):** Si una actualización en segundo plano interrumpe una lectura activa o la caída de una API externa deja inoperante el lector por ausencia del respaldo local previsto, se descontará el **$1\%$ del pago del hito correspondiente** por cada incidente crítico no subsanado en 48 horas.
* **Retrasos injustificados en el cronograma (`[RSG-12]`):** El incumplimiento injustificado en las fechas de entrega de los hitos de ruta crítica acarreará una cláusula penal moratoria equivalente al **$0,5\%$ del valor del hito retrasado por cada día calendario de mora**, sin exceder el $10\%$ del valor total del contrato.

**9.2 Fuerza mayor:** Ninguna de las partes será responsable por retrasos derivados de eventos de fuerza mayor debidamente comprobados, siempre que se notifiquen dentro de las 48 horas siguientes a su ocurrencia.

---

### CLÁUSULA DÉCIMA — TERMINACIÓN Y SOLUCIÓN DE CONTROVERSIAS
El contrato podrá darse por terminado por mutuo acuerdo, por cumplimiento del objeto o por incumplimiento grave de las obligaciones de calidad accesible o confidencialidad aquí pactadas. Toda controversia derivada de la interpretación o ejecución del presente contrato se resolverá en primera instancia mediante arreglo directo entre las partes en un término de diez (10) días hábiles y, de persistir, se someterá a los mecanismos alternativos de solución de conflictos previstos en la legislación colombiana.

Para constancia se firma en dos ejemplares del mismo tenor, a los ____ días del mes de __________ de 2026.

| Por EL CONTRATANTE | Por EL CONTRATISTA |
|---|---|
| _______________________________ | _______________________________ |
| **Comité Evaluador Calidad de Software** | **Santiago Castro Herrera** (Representante Grupo 16) |
| Universidad Nacional de Colombia | Equipo Consultor ScreenReader |