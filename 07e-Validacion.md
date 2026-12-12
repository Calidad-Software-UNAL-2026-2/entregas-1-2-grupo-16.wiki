## 1. Identificación del proceso

- **Nombre del proceso:** Validación
- **Relacionado con (de la tabla de selección de 07a):** Calidad
- **Justificación de la selección:** Es importante evaluar si el software que se construyó cumple con su objetivo, de lo contrario no será de utilidad para el usuario final ni resolverá los problemas que pretendía resolver en un inicio

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

> **Es obligatorio citar textualmente cada cláusula seleccionada.**

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) Preparar la validación**: a.1 (Definir la estrategia de validación), a.2 (Identificar las restricciones del sistema según la estrategia de validación para incorporarlas en los requisitos de las partes interesadas), a.3 (Definir el propósito, condiciones y criterios de cumplimiento de cada acción de validación), a.4 (Seleccionar métodos apropiados de validación y criterios asociados a cada acción de validación), a.5 (Identificar o planear los sistemas habilitantes o servicios necesarios para apoyar la validación), a.6 (Obtener acceso a los sistemas habilitantes o servicios que se usarán para apoyar la validación) | Parcial | Permite definir qué vamos a evaluar, bajo qué condiciones y con qué recursos contamos |
|**b) Realizar la validación**: b.1 (Definir los procedimientos de validación, cada uno apoyando una o varias acciones de validación), b.2 (Realizar los procedimientos de validación en el entorno definido) | Aplica | Permite ejecutar el proceso de validación como tal según las reglas establecidas para ello |
|**c) Administrar los resultados de validación**: c.1 (Revisar los resultados de validación, anomalías encontradas y acciones de seguimiento), c.3 (Obtener la aprobación de las partes interesadas de que el sistema o elemento de software cumple con sus necesidades)| Aplica parcialmente | Sirve para identificar si el sistema cumple con las necesidades del usuario y qué se puede mejorar |

Queda por fuera: c.2, c.4 y c.5

## 3. Caracterización según CMMI

> **Es obligatorio citar textualmente cada cláusula seleccionada.**

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG1 Preparar la Validación** | Parcial |  |
| SP 1.1 Seleccionar Productos para Validación | Parcial | Se incluyen los elementos básicos y más críticos de la aplicación para evaluarlos con los usuarios |
| SP 1.2 Establecer el Ambiente de Validación | Parcial | No se replica el entorno de forma exacta a un entorno real, pero si se generan datos de prueba y se dan condiciones básicas para realizar las pruebas |
| SP 1.3 Establecer Procedimientos y Criterios de Validación | Parcial | No se diseñan nuevos casos de prueba, sino que se utiliza lo que ya se preparó en las historias de usuario con sus criterios de aceptación y umbrales |
| **SG2 Validar el producto o sus componentes** | Aplica | Se hace una revisión del software de la mano del usuario para medir su aceptación y que tan útil es realmente |
| SP 2.1 Realizar la Validación | Aplica | Permite recopilar información sobre cómo el usuario percibe y recibe el software [Preguntar] |
| SP 2.2 Analizar los Resultados de la Validación | Aplica | Permite evaluar si la aplicación realmente resuelve las necesidades del usuario o si se deben realizar ajustes |

No se si colocarles que aplica o aplica parcialmente porque aunque si se realiza, no se hace con mucha rigurosidad

## 4. Narrativa de implementación consolidada

Una vez caracterizado el proceso, redacte aquí una única narrativa que **integre absolutamente todas las cláusulas normativas seleccionadas** (ISO y CMMI, de todos los procesos), a modo de historia con un ejemplo práctico de implementación — de la misma forma en que se hizo en [[02a-Tailoring-Normativo-Requisitos]] y en [[04a-Tailoring-Normativo-Planificacion-Proyecto]].

### 4.1 Preparación: Selección de elementos a evaluar, ambiente y recursos.
Para llevar a cabo el proceso de validación, el equipo definió qué elementos o partes específicas de la aplicación se buscan evaluar. En este caso, se eligió evaluar la fluidez de navegación en los documentos y selección de archivos, la calidad de las alertas verbales y la narración de texto, y la facilidad para usar el dispositivo Braille. Para llevarlo a cabo, sería necesario hacer las pruebas con 5 usuarios reales que tengan discapacidades visuales, que se podrían contactar a través de organizaciones o instituciones donde haya presencia de estas personas y estén interesadas en implementar nuevas estrategias de acceso a la información. La percepción de los usuarios se obtendrá a través de pruebas de usabilidad System Usability Scale (SUS), que consiste en una prueba rápida de 10 preguntas que mide qué tan fácil y útil perciben los usuarios de la aplicación y las funcionalidades previamente seleccionadas.

### 4.2 Ejecución: Procedimientos a seguir.
Después de permitir al usuario interactuar con las funcionalidades de navegación, narración y Braille físico, se le solicita responder 10 preguntas de satisfacción, donde el usuario podría responder con valores entre 1 ("totalmente en desacuerdo") y 5 ("totalmente de acuerdo"). Se buscará alternar entre preguntas positivas y negativas que determinan