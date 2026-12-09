# Regresión

## Objetivos de aprendizaje

- Distinguir una tarea de regresión de una de clasificación.
- Identificar variables independientes y variable objetivo numérica.
- Interpretar predicciones y errores mediante MAE y RMSE.
- Revisar críticamente las features y supuestos de un análisis asistido por IA.

## Conceptos principales

La regresión estima un valor numérico, por ejemplo un importe o una duración. A diferencia de la clasificación, cuyo resultado es una categoría, la regresión produce una cantidad y debe evaluarse considerando la magnitud de los errores y el contexto de uso. Una predicción es una estimación, no una certeza ni una explicación causal.

## Desarrollo de contenidos

- **Variables:** las variables independientes o features aportan información al modelo; la variable objetivo numérica es el valor que se busca estimar. Definir correctamente la unidad, el horizonte y el momento de predicción es esencial.
- **Selección de features:** evaluar disponibilidad, calidad y pertinencia, así como posibles variables que revelen indirectamente el resultado o no estén presentes al usar el modelo.
- **Entrenamiento:** el modelo se ajusta usando ejemplos con valores objetivo conocidos y se evalúa con datos separados que simulan casos no vistos.
- **MAE:** error absoluto medio; resume el tamaño medio de los errores absolutos en la misma unidad de la variable objetivo.
- **RMSE:** raíz del error cuadrático medio; también se expresa en la unidad objetivo, pero penaliza más los errores grandes por el efecto de elevarlos al cuadrado.
- **Caso propuesto:** estimar una variable numérica con datos bancarios sintéticos que se crearán más adelante. No se incluye aún dataset ni se define una variable concreta; deberá seleccionarse y documentarse al preparar el material práctico.

## Aplicación de IA

La IA puede ayudar a delimitar la variable objetivo, proponer variables candidatas y explicar MAE y RMSE en términos del negocio. Se deben revisar las unidades, la distribución de errores, los casos extremos y la adecuación de los datos. Una métrica promedio no describe por sí sola el riesgo de cada predicción.

## Laboratorios

Las prácticas se incorporarán posteriormente. El caso bancario con datos sintéticos es una propuesta para desarrollar, no un dataset ni un laboratorio disponible.

## Conceptos clave

**Regresión**, **variable independiente**, **variable objetivo**, **predicción**, **MAE**, **RMSE**, **error** y **generalización**.
