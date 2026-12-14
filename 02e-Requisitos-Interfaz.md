# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

| Sistema/Servicio externo | Tipo de interacción | Justificación/Origen |
|---|---|---|
| pypdf/pdfplumber | Librería de Python para la extracción de texto de documentos PDF | Necesario para procesar el texto de un documento con extensión PDF |
| python-docx | Librería de Python para la extracción de texto de documentos Word | Necesario para procesar el texto de un documento con extensión Word |
| beautifulsoup | Librería de Python para la extracción de texto de documentos HTML | Necesario para procesar el texto de un documento con extensión HTML |
| HuggingFace/spaCy/APIs a modelos (OpenAI API , Google AI Studio, Anthropic) | Procesa el texto a lenguaje natural | Necesario para resumir y limpiar los textos extraídos, para funciones como la contextualización del documento |
| API Amazon Polly | Convierte el texto a audio sintético con una voz que suena natural | Necesario para leer el contenido de los documentos |
| louis | Librería de Python para traducir texto a lenguaje Braille | Necesario para transformar el texto en español a lenguaje Braille comprensible para el dispositivo físico |
| BRLTTY | Controlador que permite la conexión del dispositivo Braille físico con el dispositivo de lectura vía USB | Necesario para transferir la información traducida al dispositivo Braille |
| Audios de retroalimentación pregrabados | Reproduce los audios ante ciertos eventos del sistema | Necesario para informar al usuario el estado de cada interacción que realiza con el sistema |
| Vosk | Librería de Python para reconocimiento de voz del usuario | Necesario para procesar los comandos de voz emitidos por el usuario |

<!-- Revisión completa hasta 02e -->

<!-- Revisión  Correcta Juan José -->
  