# Clasificación

## Objetivos de aprendizaje

- Reconocer cuándo una pregunta corresponde a clasificación.
- Relacionar variables predictoras y categoría objetivo con el problema de supervivencia del Titanic.
- Interpretar matriz de confusión, accuracy, precision y recall.
- Evaluar de manera crítica features y resultados sugeridos por IA.

## Conceptos principales

La clasificación es una tarea supervisada cuyo resultado es una categoría. En clasificación binaria hay dos clases posibles, aunque los datos y la decisión pueden requerir tratar explícitamente costos distintos para cada tipo de error. Predecir una clase no es lo mismo que explicar por qué ocurrió el resultado.

## Desarrollo de contenidos

- **Caso propuesto:** estimar si un pasajero del Titanic sobrevivió o no. La variable objetivo es la supervivencia; las variables predictoras candidatas deben seleccionarse según su disponibilidad al momento de predicción y su significado.
- **Selección de features:** considerar relevancia, calidad, disponibilidad y posibles fugas de información. Una asociación observada no garantiza que una feature sea apropiada para uso futuro.
- **Entrenamiento y predicción:** el modelo aprende relaciones a partir de ejemplos etiquetados y genera categorías o puntuaciones para casos nuevos. La calidad se mide en datos de evaluación separados.
- **Matriz de confusión:** cruza clases reales y predichas para distinguir verdaderos positivos, verdaderos negativos, falsos positivos y falsos negativos.
- **Métricas:** accuracy es la proporción total de predicciones correctas; precision mide qué proporción de las predicciones positivas fueron correctas; recall mide qué proporción de los positivos reales se identificaron. En clases desbalanceadas, accuracy puede ocultar un desempeño deficiente.
- **Interpretación:** las métricas dependen del umbral, la composición de datos y el costo del error. Deben leerse junto con el propósito de la predicción y las limitaciones de la muestra.

## Aplicación de IA

La IA puede asistir en la formulación del objetivo, proponer features y explicar métricas o patrones de error. Se debe comprobar que las variables estén disponibles en el escenario de uso, que no filtren la respuesta y que la evaluación refleje la población pertinente. Titanic es un ejemplo didáctico, no una base para decisiones actuales.

## Laboratorios

Las prácticas se incorporarán posteriormente. Titanic es el caso principal propuesto; no se incluye aquí un dataset, un laboratorio completo ni resultados de ejecución.

## Conceptos clave

**Clasificación binaria**, **feature**, **variable objetivo**, **matriz de confusión**, **accuracy**, **precision**, **recall** y **fuga de información**.
