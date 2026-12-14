# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

# Funcionalidad 1. Compatibilidad con líneas Braille

Cuando el usuario final (persona con discapacidad visual) conecta un dispositivo de línea Braille físico a su smartphone, tableta o PC, el sistema detecta automáticamente el periférico y habilita la transmisión del texto hacia este. Para iniciar la lectura táctil, el sistema traduce en tiempo real el contenido de la interfaz, las páginas web o los documentos cargados (PDF, Word, HTML) a los caracteres del dispositivo.
La transmisión táctil refleja exclusivamente el documento activo o la sección de la aplicación que el usuario esté enfocando en ese instante. Si el usuario alterna entre varios documentos abiertos, la línea Braille se actualizará automáticamente para mostrar únicamente el texto del archivo que se encuentre en primer plano.
Si el usuario tiene la lectura en voz alta activa al momento de usar el dispositivo, el sistema sincronizará ambas salidas y le permitirá utilizar los botones físicos de la línea Braille como controles de navegación. Al presionarlos, el usuario podrá pausar, reanudar, retroceder o avanzar en la lectura, lo cual detendrá o desplazará instantáneamente tanto el audio de la síntesis de voz como los pines del hardware.
El uso de este periférico cambia el método de interacción, pero no altera el estado del documento en la aplicación. El progreso de lectura y la posición exacta en el texto se conservarán y registrarán continuamente, similar a como un reproductor de audiolibros recuerda el minuto exacto donde se cerró la lectura, permitiendo al usuario desconectar la línea Braille y retomar la lectura mediante comandos de voz exactamente en el mismo punto donde dejó de leer con las manos.


## Requisito de calidad asociado

Tras la conexión de un dispositivo de línea Braille a la aplicación, la traducción y transmisión táctil del texto hacia el periférico debe reflejarse en un tiempo máximo de 2 segundos tras la carga del documento o la ejecución de un comando, garantizando esta respuesta en el 99.5% de los casos, incluso si el usuario alterna rápidamente entre archivos PDF, Word o HTML, sin desincronizar el flujo de la lectura en voz alta si esta se encuentra activa. Se verificará con pruebas de estrés y de integración de hardware, comprobando que los botones del dispositivo ejecuten correctamente los controles de navegación (pausar, reanudar, retroceder o avanzar en la lectura) en esos mismos 2 segundos, que la salida táctil actualice exclusivamente el texto del archivo en primer plano, y que la posición exacta de lectura se conserve sincronizada en el sistema tanto al momento de conectar como de desconectar el periférico.

## Justificación de la decisión

Esta integración materializa la accesibilidad universal que sustenta el proyecto "ScreenReader". Es una característica crítica para incluir a usuarios con sordoceguera, quienes no pueden beneficiarse de la tecnología de síntesis de voz. Además, otorga autonomía a los usuarios con discapacidad visual que requieren privacidad al revisar datos sensibles en entornos públicos, o que necesitan estudiar textos con ortografía compleja, código o formatos donde el audio resulta insuficiente. Su implementación es un paso estratégico para asegurar que la aplicación sea bien recibida y alcance el índice de satisfacción superior al 85% esperado en las pruebas de usabilidad.

# Funcionalidad 2. Generación automática de contextualización

Como decisión del equipo, se propone incorporar una funcionalidad que permita generar una contextualización previa de los documentos cargados por el usuario. Mediante técnicas de inteligencia artificial, el sistema analizará el contenido del documento y generará una breve introducción que explique de qué trata, cuál es su temática principal y qué tipo de información puede encontrar el usuario en él. Esta contextualización podrá ser reproducida en voz alta antes de iniciar la lectura completa, permitiendo que las personas con discapacidad visual tengan una idea general del contenido que van a escuchar.

## Requisito de calidad asociado

La contextualización generada deberá presentar de manera clara, breve y comprensible la temática general del documento, manteniendo coherencia con su contenido original y evitando incorporar información que no esté presente en él. Además, deberá estar disponible en formato de audio para garantizar su accesibilidad a personas con discapacidad visual.

## Justificación de la decisión

Se escogió esta funcionalidad porque las personas con discapacidad visual pueden tener dificultades para identificar rápidamente la temática y estructura de un documento antes de comenzar su lectura. Al incorporar una contextualización previa, ScreenReader permitirá que los usuarios conozcan de qué trata el contenido, tengan una orientación inicial y puedan decidir si desean escuchar el documento completo o no. De esta manera, se mejora la experiencia de navegación y comprensión de la información, aprovechando las capacidades de la inteligencia artificial.

<!-- Revisado  ✅ -->
<!-- Revisión  Correcta Juan José -->