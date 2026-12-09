# 0200 - Ciencia de Datos con Agentes de IA

## Objetivos de aprendizaje

- Comprender cómo la inteligencia artificial transforma el proceso de ciencia de datos.
- Reconocer las limitaciones de los modelos de lenguaje tradicionales para realizar análisis cuantitativos.
- Comprender el funcionamiento de los intérpretes de código y su importancia para el análisis de datos.
- Identificar el papel de Python y sus principales bibliotecas en ciencia de datos.
- Conocer Google Colab como entorno para desarrollar y ejecutar análisis con Python.
- Diferenciar las capacidades de los agentes Investigador y Analista de Microsoft 365 Copilot.
- Comprender cómo utilizar agentes de IA durante las distintas etapas de un proyecto de ciencia de datos.

## 1. Inteligencia artificial aplicada a la ciencia de datos

Tradicionalmente, un proyecto de ciencia de datos requiere conocimientos de programación, estadística, procesamiento de datos y técnicas de Machine Learning.

Los profesionales deben comprender el problema, obtener información, preparar datasets, desarrollar análisis, construir modelos e interpretar resultados.

La incorporación de inteligencia artificial generativa permite transformar esta forma de trabajo.

En lugar de escribir manualmente cada instrucción, podemos expresar objetivos en lenguaje natural y utilizar IA para generar código, ejecutar análisis, interpretar resultados y explorar nuevas hipótesis.

Esto no elimina la necesidad de comprender los métodos utilizados. Cambia la forma de interactuar con las herramientas y permite dedicar mayor atención a los problemas que queremos resolver.

**La IA permite pasar de ejecutar procedimientos técnicos a dirigir procesos analíticos mediante lenguaje natural.**

## 2. Limitaciones de los modelos de lenguaje para analizar datos

Los modelos de lenguaje (LLM) están diseñados principalmente para comprender y generar lenguaje.

Pueden explicar conceptos estadísticos, sugerir métodos de análisis, interpretar información y generar código.

Sin embargo, utilizar un LLM para responder preguntas sobre datos no equivale necesariamente a ejecutar un análisis sobre ellos.

### Principales limitaciones

- **Cálculos numéricos:** pueden cometer errores al realizar operaciones matemáticas directamente mediante generación de texto.
- **Grandes volúmenes de datos:** no siempre pueden procesar todos los registros de un dataset dentro de su contexto.
- **Exactitud:** pueden generar resultados plausibles que no corresponden a cálculos efectivamente realizados.
- **Reproducibilidad:** una respuesta textual no garantiza que podamos repetir el procedimiento.
- **Verificación:** es necesario distinguir entre una interpretación generada y un resultado obtenido mediante operaciones ejecutadas.

### ¿Cómo superar estas limitaciones?

Una alternativa consiste en combinar las capacidades de razonamiento y generación de lenguaje de los LLM con herramientas capaces de ejecutar operaciones sobre los datos.

Por ejemplo, un modelo puede generar instrucciones Python para calcular estadísticas, transformar información o construir visualizaciones.

El código se ejecuta en un entorno especializado y los resultados pueden utilizarse para elaborar una respuesta.

De esta manera, combinamos:

**Lenguaje natural + Generación de código + Ejecución + Interpretación de resultados.**

## 3. Intérpretes de código

Un intérprete de código permite ejecutar instrucciones escritas en un lenguaje de programación.

En ciencia de datos, Python es uno de los lenguajes más utilizados debido a su ecosistema de bibliotecas científicas.

Los sistemas de IA que incorporan capacidades de ejecución de código pueden transformar una solicitud expresada en lenguaje natural en operaciones computacionales.

### Funcionamiento general

1. El usuario plantea una pregunta sobre los datos.
2. La IA interpreta el objetivo del análisis.
3. Genera código para resolver el problema.
4. El código se ejecuta en un entorno computacional.
5. Se obtienen resultados, estadísticas o visualizaciones.
6. La IA interpreta los resultados y responde al usuario.
7. El profesional revisa y valida el procedimiento.

### Ventajas

- Mayor precisión en operaciones cuantitativas ejecutadas.
- Procesamiento de datasets.
- Automatización de transformaciones.
- Generación de visualizaciones.
- Posibilidad de inspeccionar el código.
- Reutilización y reproducibilidad de los análisis.

La ejecución de código no garantiza automáticamente que un análisis sea correcto. También deben verificarse los datos, las transformaciones, los métodos y las conclusiones.

## 4. Python para ciencia de datos

Python es uno de los principales lenguajes utilizados para análisis de datos, estadística, visualización y Machine Learning.

Su ecosistema permite desarrollar procesos analíticos completos.

### Principales bibliotecas

| Biblioteca | Aplicación |
|---|---|
| NumPy | Operaciones numéricas y trabajo con arrays. |
| pandas | Manipulación, transformación y análisis de datos tabulares. |
| Matplotlib | Creación de gráficos y visualizaciones. |
| Seaborn | Visualización estadística. |
| scikit-learn | Desarrollo y evaluación de modelos de Machine Learning. |

Estas bibliotecas permiten implementar diferentes etapas del proceso de ciencia de datos.

### Código generado mediante IA

La IA puede ayudar a generar instrucciones Python a partir de solicitudes en lenguaje natural.

Por ejemplo:

- Calcular estadísticas descriptivas.
- Agrupar registros por categorías.
- Identificar valores faltantes.
- Construir histogramas.
- Generar matrices de correlación.
- Preparar variables para Machine Learning.
- Entrenar y evaluar modelos.

El profesional puede inspeccionar el código para comprender cómo se obtuvieron los resultados.

### Importancia de conservar el código

El código generado constituye un recurso que puede reutilizarse fuera de la conversación con la IA.

Guardar archivos `.py` permite:

- Repetir análisis.
- Modificar procedimientos.
- Documentar transformaciones.
- Verificar cálculos.
- Compartir soluciones.
- Integrar operaciones en procesos más amplios.

La disponibilidad de código descargable depende de las capacidades de la herramienta utilizada.

## 5. Google Colab

Google Colab es un entorno de notebooks que permite escribir y ejecutar código Python desde un navegador.

Es una herramienta utilizada para experimentar con análisis de datos y Machine Learning.

### Características

- Ejecución de Python.
- Uso de bibliotecas científicas.
- Trabajo con datasets.
- Visualización de resultados.
- Documentación mediante notebooks.
- Integración de explicaciones, código y resultados.

Los notebooks permiten combinar texto, instrucciones ejecutables y visualizaciones en un mismo documento.

### Google Colab e inteligencia artificial

Un flujo de trabajo posible consiste en utilizar IA para generar código Python y ejecutarlo posteriormente en Google Colab.

Esto permite inspeccionar, modificar y reutilizar los procedimientos generados.

**Google Colab es un entorno de ejecución y experimentación, mientras que un agente de IA puede asistir en la formulación y resolución de problemas analíticos.**

Su utilización práctica durante la capacitación dependerá de la disponibilidad y las políticas de acceso de la organización.

## 6. Agentes de IA en Microsoft 365 Copilot

Microsoft 365 Copilot incorpora agentes especializados que permiten abordar tareas utilizando diferentes capacidades y herramientas.

En ciencia de datos, resulta especialmente interesante distinguir entre la investigación de información y el análisis computacional de datasets.

### Agente Investigador (Researcher)

El Agente Investigador está orientado a realizar investigaciones complejas a partir de información procedente de múltiples fuentes.

Puede ayudar a:

- Investigar un problema de negocio.
- Consultar y sintetizar información de diferentes fuentes disponibles.
- Identificar antecedentes y tendencias.
- Comparar información.
- Elaborar informes de investigación.
- Identificar preguntas que requieren análisis adicional.

Su principal aporte consiste en **reunir, contrastar y sintetizar información para comprender mejor un problema**.

Por ejemplo, ante un proyecto de análisis de abandono de clientes, podríamos utilizarlo para investigar:

- Qué factores suelen relacionarse con el abandono.
- Qué indicadores se utilizan para estudiar la retención.
- Qué estrategias aplican las organizaciones.
- Qué hipótesis convendría investigar utilizando datos propios.

El acceso a fuentes depende de las conexiones, permisos y configuraciones disponibles.

### Agente Analista (Analyst)

El Agente Analista está especializado en el análisis de datos mediante lenguaje natural.

Permite formular preguntas sobre archivos y conjuntos de datos, solicitar operaciones analíticas y obtener resultados acompañados de explicaciones y visualizaciones.

Entre sus aplicaciones se encuentran:

- Exploración de datasets.
- Cálculo de estadísticas.
- Identificación de tendencias.
- Comparación de grupos.
- Detección de valores atípicos.
- Análisis de relaciones entre variables.
- Generación de visualizaciones.
- Interpretación de resultados.

El Agente Analista puede utilizar capacidades de ejecución de código Python para resolver tareas analíticas.

Su valor consiste en permitir que el usuario exprese qué necesita analizar sin tener que escribir manualmente cada procedimiento.

Las operaciones avanzadas de Machine Learning y las opciones para recuperar código deben comprobarse en el entorno disponible.

### Investigador vs. Analista

| Aspecto | Agente Investigador | Agente Analista |
|---|---|---|
| Objetivo principal | Investigar y sintetizar información | Analizar datos |
| Entradas principales | Fuentes documentales e información disponible | Datasets y archivos de datos |
| Actividades | Investigación, comparación y síntesis | Cálculos, exploración y visualización |
| Resultados | Informes y conclusiones fundamentadas | Resultados analíticos, tablas y gráficos |
| Aplicación en ciencia de datos | Comprensión del problema y contexto | Exploración y análisis cuantitativo |

**Los agentes pueden cumplir funciones complementarias dentro de un mismo proyecto de ciencia de datos.**

Esto no implica que exista una orquestación automática entre ambos.

## 7. El nuevo proceso de ciencia de datos asistido por IA

La incorporación de agentes permite replantear cómo desarrollamos un proyecto de ciencia de datos.

El proceso conserva sus etapas fundamentales, pero cambia la forma de ejecutar muchas de sus actividades.

### 1. Comprensión del problema

Identificar qué necesita resolver la organización.

**IA:** investigar el contexto, formular preguntas y explorar posibles enfoques.

**Agente destacado:** Investigador.

### 2. Comprensión de los datos

Identificar qué información está disponible y qué preguntas podemos responder.

**IA:** explorar datasets, describir variables, calcular estadísticas iniciales y sugerir análisis.

**Agente destacado:** Analista.

### 3. Preparación de datos

Identificar problemas de calidad y realizar las transformaciones necesarias.

**IA:** ayudar a detectar valores faltantes, inconsistencias, duplicados y posibles transformaciones.

**Agente destacado:** Analista.

### 4. Análisis exploratorio

Comprender distribuciones, relaciones y patrones.

**IA:** generar estadísticas, visualizaciones y nuevas preguntas de investigación.

**Agente destacado:** Analista.

### 5. Modelado

Seleccionar técnicas y desarrollar modelos de Machine Learning.

**IA:** sugerir algoritmos, generar código y asistir en la construcción de modelos.

La ejecución dependerá de las herramientas y bibliotecas disponibles.

### 6. Evaluación

Determinar si los resultados son confiables y útiles.

**IA:** ayudar a calcular métricas, interpretar errores y comparar alternativas.

El profesional debe validar la metodología y los resultados.

### 7. Comunicación y toma de decisiones

Transformar los resultados en información útil para el negocio.

**IA:** sintetizar hallazgos, elaborar explicaciones y proponer recomendaciones.

Las decisiones deben considerar el contexto, los riesgos y las limitaciones del análisis.

## 8. De las preguntas de Excel al análisis con agentes

Una forma de comenzar a utilizar el Agente Analista consiste en formular preguntas similares a las que resolveríamos tradicionalmente mediante Excel.

Por ejemplo:

- ¿Cuántos registros tiene este dataset?
- ¿Qué columnas contiene?
- ¿Cuál es el promedio de edad?
- ¿Cuántos registros corresponden a cada categoría?
- ¿Existen valores faltantes?
- ¿Qué variables presentan mayor dispersión?
- ¿Cómo se distribuyen los valores?
- ¿Qué diferencias existen entre dos grupos?
- ¿Qué relaciones aparecen entre las variables?

Estas preguntas permiten introducir gradualmente el análisis mediante lenguaje natural.

Posteriormente podemos avanzar hacia:

- Visualizaciones.
- Matrices de correlación.
- Selección de features.
- Modelos predictivos.
- Detección de anomalías.

El objetivo no es reemplazar Excel, sino comprender cómo los agentes de IA amplían las posibilidades de interacción con los datos.

## Conceptos clave

- Inteligencia artificial aplicada a ciencia de datos.
- Limitaciones de los LLM.
- Intérpretes de código.
- Python y bibliotecas científicas.
- Google Colab.
- Agente Investigador.
- Agente Analista.
- Análisis mediante lenguaje natural.
- Código generado por IA.
- Reproducibilidad.
- Proceso de ciencia de datos asistido por IA.

**Idea central:** La inteligencia artificial transforma la manera de desarrollar proyectos de ciencia de datos, permitiendo que los profesionales se concentren en formular problemas, dirigir análisis, validar resultados y generar conocimiento útil para la toma de decisiones.
