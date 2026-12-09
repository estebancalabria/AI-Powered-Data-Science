# Programa de capacitación: AI-Powered Data Science

## Datos generales

- **Duración total:** 8 horas.
- **Audiencia:** profesionales de Data Engineering y Data Science de una institución financiera, con conocimientos previos de análisis de datos, estadística y fundamentos de Machine Learning.
- **Herramienta principal:** Microsoft 365 Copilot - Agente Analista, sujeto a disponibilidad, licencia, configuración y políticas del entorno institucional.
- **Enfoque:** comprender y aplicar el proceso de ciencia de datos con asistencia de IA mediante fundamentos, demostraciones y prácticas que se incorporarán posteriormente.

La duración indicada corresponde al curso completo. No se establece una distribución horaria definitiva por módulo.

## Objetivos

- Comprender las etapas de ciencia de datos y las diferencias entre EDA y Machine Learning.
- Usar agentes de IA de manera crítica para apoyar exploración, preparación, análisis e interpretación.
- Reconocer problemas de clasificación, regresión y detección de anomalías, y métricas iniciales.
- Evaluar calidad de datos, resultados, limitaciones y riesgos antes de recomendar acciones.
- Formular buenas preguntas, inspeccionar código generado cuando esté disponible y favorecer documentación y reproducibilidad.

## Programa detallado

### 0100 - Introducción a Ciencia de Datos

- Qué es la ciencia de datos, sus objetivos y aplicaciones.
- Proceso de ciencia de datos y carácter iterativo de sus etapas.
- Diferencias entre análisis exploratorio y Machine Learning.
- Tipos de problemas que pueden resolverse mediante datos.
- Importancia del conocimiento del negocio para definir preguntas e interpretar hallazgos.

### 0200 - Ciencia de Datos con Agentes de IA

- Inteligencia artificial aplicada a ciencia de datos.
- Limitaciones de los LLM tradicionales para analizar datos.
- Diferencias entre respuestas generadas y análisis ejecutados mediante código.
- Introducción al Agente Analista de Microsoft 365 Copilot: capacidades observadas y limitaciones del entorno.
- Introducción al uso de Python para analizar datos mediante IA, sin asumir disponibilidad de bibliotecas en el agente.
- Primeras preguntas sobre datasets y consultas exploratorias similares a operaciones de Excel.
- Inspección y conservación del código generado cuando la función esté disponible.
- No se incluye creación de agentes personalizados.

### 0300 - Análisis Exploratorio de Datos

- Qué es el análisis exploratorio de datos (EDA).
- Estadística descriptiva y distribuciones de variables.
- Identificación de patrones y visualización mediante Matplotlib.
- Histogramas, diagramas de dispersión y matriz de correlación.
- Interpretación de correlaciones y diferencia entre correlación y causalidad.
- Análisis exploratorio asistido por IA.
- Titanic como dataset principal propuesto para introducir EDA; se incorporará posteriormente desde una fuente aprobada.

### 0400 - Machine Learning

- Qué es Machine Learning y diferencias frente al análisis exploratorio.
- Aprendizaje supervisado y no supervisado.
- Problemas de clasificación, regresión y detección de anomalías.
- Features y variable objetivo.
- Proceso de Machine Learning: separación entre entrenamiento y prueba, entrenamiento y evaluación.
- Sobreajuste y generalización.
- Introducción al pipeline de datos y al pipeline de Machine Learning.
- Importancia de preparar datos: la limpieza se introduce aquí, y su tratamiento detallado se reserva para el módulo 0800.

### 0500 - Clasificación

- Qué es un problema de clasificación y clasificación binaria.
- Variables predictoras y selección de features asistida por IA.
- Entrenamiento de modelos y predicción de categorías.
- Matriz de confusión, accuracy, precision y recall.
- Interpretación de resultados y costos de distintos errores.
- Caso principal propuesto: Titanic; predecir la supervivencia de los pasajeros.

### 0600 - Regresión

- Qué es un problema de regresión y diferencias entre clasificación y regresión.
- Predicción de valores numéricos.
- Variables independientes, variable objetivo y selección de features.
- Entrenamiento y evaluación mediante MAE y RMSE.
- Interpretación de predicciones y errores.
- Caso propuesto: predicción de una variable numérica con datos bancarios sintéticos, que todavía no se incluyen.

### 0700 - Detección de Anomalías

- Qué es una anomalía y diferencias entre anomalías y valores atípicos.
- Distribuciones y detección estadística.
- Z-score y rango intercuartílico (IQR).
- Identificación e interpretación de comportamientos inusuales.
- Falsos positivos y necesidad de revisión.
- Caso propuesto: transacciones bancarias inusuales. Una anomalía no implica necesariamente fraude.

### 0800 - Limpieza y Calidad de Datos

- Importancia y diagnóstico de la calidad de datos.
- Valores faltantes y registros duplicados.
- Tipos de datos incorrectos, formatos inconsistentes y valores inválidos.
- Transformaciones y preparación de features.
- Identificación de problemas mediante IA.
- Validación y documentación de las transformaciones.
- Efecto de la calidad de datos sobre los análisis y resultados de Machine Learning.

### 0900 - Toma de Decisiones

- De los datos a las decisiones e identificación de problemas de negocio.
- Formulación de preguntas analíticas y evaluación de datos disponibles.
- Identificación de oportunidades mediante IA y selección de técnicas.
- Interpretación de resultados y generación de recomendaciones.
- Limitaciones, riesgos y validación profesional de conclusiones.
- Actividad integradora: partir de un problema de negocio y usar IA para determinar análisis posibles, técnicas apropiadas y decisiones que podrían recomendarse.

## Consideraciones sobre herramientas y datos

Python, pandas, NumPy, Matplotlib y conceptos de scikit-learn se explican como tecnologías relevantes para ciencia de datos. No se afirma que todas estén instaladas o habilitadas en el entorno de ejecución del Agente Analista. Su disponibilidad debe comprobarse en el entorno de capacitación. Los datasets propuestos no están incluidos en esta versión del repositorio y deberán aprobarse antes de incorporarse.
