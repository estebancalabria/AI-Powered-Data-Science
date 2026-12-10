# Clasificación en Machine Learning

## Objetivos de aprendizaje

Al finalizar este módulo, los participantes podrán:

- Comprender qué es la clasificación en Machine Learning.
- Diferenciar clasificación binaria, multiclase y multietiqueta.
- Identificar las variables de entrada (*features*) y la variable objetivo (*label*).
- Conocer los principales algoritmos de clasificación y sus características.
- Comprender el proceso de preparación, entrenamiento y evaluación.
- Interpretar probabilidades y umbrales de clasificación.
- Construir e interpretar una matriz de confusión.
- Comprender las métricas Accuracy, Precision, Recall y F1-score.
- Reconocer problemas de sobreajuste, desbalance de clases y fuga de información.
- Comparar modelos considerando sus resultados técnicos y su utilidad para el negocio.
- Comprender cómo los agentes de IA pueden asistir en el desarrollo de modelos de clasificación.

---

# 1. ¿Qué es la clasificación?

La **clasificación** es una técnica de aprendizaje supervisado cuyo objetivo es predecir la categoría a la que pertenece una observación.

El modelo aprende patrones a partir de ejemplos históricos que incluyen características de entrada y una categoría conocida.

Posteriormente, utiliza esos patrones para clasificar nuevas observaciones.

### Ejemplos de clasificación en instituciones financieras

- Predecir si un préstamo presentará incumplimiento.
- Identificar clientes con probabilidad de abandonar un servicio.
- Clasificar solicitudes según categorías de riesgo.
- Determinar si una operación requiere revisión.
- Clasificar reclamos según su categoría.
- Identificar documentos según su tipo.

En todos estos casos, el resultado es una categoría.

## 1.1. Clasificación versus regresión

| Característica | Clasificación | Regresión |
|---|---|---|
| Objetivo | Predecir categorías. | Estimar valores numéricos. |
| Variable objetivo | Categórica. | Numérica. |
| Ejemplo | ¿Incumplirá un préstamo? | ¿Cuál será el importe de operaciones? |
| Resultado | 0 o 1, o varias categorías. | Valor numérico. |
| Métricas habituales | Accuracy, Precision, Recall, F1-score. | MAE, RMSE, R². |

La clasificación puede producir probabilidades asociadas con las categorías, pero su tarea principal es identificar clases.

---

# 2. Tipos de clasificación

## 2.1. Clasificación binaria

La clasificación binaria utiliza dos categorías posibles.

Por ejemplo:

**Incumplimiento = 0 o 1**

Donde:

- `0`: no se produjo incumplimiento.
- `1`: se produjo incumplimiento.

Otros ejemplos:

- Abandono: Sí / No.
- Requiere revisión: Sí / No.
- Documento válido: Sí / No.

La clasificación binaria es uno de los problemas más habituales de Machine Learning.

## 2.2. Clasificación multiclase

En clasificación multiclase existen más de dos categorías posibles, pero cada observación pertenece a una única categoría.

Por ejemplo, podríamos clasificar solicitudes en:

- Riesgo bajo.
- Riesgo medio.
- Riesgo alto.

El modelo intenta seleccionar una de las categorías disponibles.

## 2.3. Clasificación multietiqueta

En clasificación multietiqueta, una observación puede pertenecer simultáneamente a varias categorías.

Por ejemplo, un reclamo podría estar relacionado con:

- Tarjetas.
- Facturación.
- Atención al cliente.

Las categorías no son necesariamente excluyentes.

---

# 3. Features y variable objetivo

En aprendizaje supervisado necesitamos identificar qué información utilizará el modelo y qué resultado queremos predecir.

## 3.1. Features

Las **features** son las características utilizadas como entradas.

Generalmente se representan mediante `X`.

En un problema de riesgo crediticio podrían incluir:

- Edad.
- Ingreso mensual.
- Monto del préstamo.
- Cuota mensual.
- Antigüedad laboral.
- Historial de atrasos.
- Porcentaje de endeudamiento.

## 3.2. Label o Target

La **variable objetivo** representa la categoría que queremos predecir.

Generalmente se representa mediante `y`.

Por ejemplo:

`y = Incumplimiento`

Donde:

- `0`: no hubo incumplimiento.
- `1`: hubo incumplimiento.

## 3.3. Definición del objetivo

Antes de entrenar, debemos definir exactamente qué significa la categoría.

Por ejemplo:

¿Qué consideramos incumplimiento?

- ¿Un atraso de un día?
- ¿Un atraso superior a treinta días?
- ¿Un atraso superior a noventa días?
- ¿Durante qué período?

La definición debe responder a una necesidad concreta del negocio.

**Un modelo puede aprender correctamente una etiqueta mal definida y producir resultados que no sean útiles.**

---

# 4. Principales algoritmos de clasificación

Existen numerosos algoritmos de clasificación.

Cada uno utiliza un enfoque diferente para aprender patrones.

No existe un algoritmo universalmente superior.

La selección depende de los datos, el problema, las restricciones y los requisitos de interpretación.

---

# 5. Regresión logística (Logistic Regression)

La **regresión logística** es uno de los algoritmos más utilizados para clasificación binaria.

Aunque contiene la palabra regresión, se utiliza para estimar probabilidades asociadas con una categoría.

## 5.1. ¿Cómo funciona?

El modelo combina las características mediante una función lineal y transforma el resultado utilizando una función logística o sigmoide.

La función sigmoide transforma valores reales en números comprendidos entre 0 y 1.

Esto permite interpretar el resultado como una probabilidad estimada bajo los supuestos del modelo.

Por ejemplo:

**Probabilidad estimada de incumplimiento = 0,78**

Podemos interpretar que el modelo asigna una probabilidad del 78 % a la categoría de incumplimiento.

Sin embargo, esa probabilidad debe evaluarse y calibrarse antes de considerarla confiable.

## 5.2. Umbral de clasificación

Para convertir una probabilidad en una categoría podemos utilizar un umbral.

Por ejemplo:

- Probabilidad menor que 0,5 → Clase 0.
- Probabilidad mayor o igual que 0,5 → Clase 1.

El umbral de 0,5 es habitual, pero no necesariamente es el más apropiado.

Modificarlo puede cambiar la cantidad de falsos positivos y falsos negativos.

## 5.3. Ventajas

- Relativamente sencilla.
- Eficiente computacionalmente.
- Permite interpretar coeficientes.
- Funciona como modelo de referencia.
- Produce estimaciones de probabilidad.

## 5.4. Limitaciones

- Su frontera de decisión es lineal respecto de las características utilizadas.
- Puede requerir transformaciones para representar relaciones complejas.
- Puede verse afectada por variables muy correlacionadas.
- Las probabilidades no necesariamente están bien calibradas.

---

# 6. Árboles de decisión (Decision Trees)

Un **árbol de decisión** construye una estructura de reglas para clasificar observaciones.

El algoritmo divide los datos según características que permiten separar las categorías.

## 6.1. Funcionamiento conceptual

Supongamos que analizamos riesgo crediticio.

Un árbol podría aprender reglas relacionadas con:

- Porcentaje de endeudamiento.
- Historial de atrasos.
- Antigüedad laboral.

Por ejemplo, podría identificar que determinados grupos de préstamos presentan mayor frecuencia histórica de incumplimiento.

Las reglas se aprenden a partir de los datos.

No deben confundirse con reglas de negocio previamente aprobadas.

## 6.2. Ventajas

- Relativamente fáciles de visualizar.
- Permiten interpretar reglas.
- Capturan relaciones no lineales.
- Pueden identificar interacciones entre variables.
- Generalmente no requieren escalado.

## 6.3. Limitaciones

- Pueden presentar sobreajuste.
- Son sensibles a cambios en los datos.
- Los árboles muy profundos pueden resultar difíciles de interpretar.
- Sus predicciones pueden variar considerablemente según la muestra.

### Hiperparámetros habituales

- `max_depth`: profundidad máxima.
- `min_samples_split`: mínimo de observaciones para dividir un nodo.
- `min_samples_leaf`: mínimo de observaciones en una hoja.

Estos parámetros permiten controlar la complejidad.

---

# 7. Random Forest

**Random Forest** es un algoritmo de aprendizaje conjunto (*ensemble learning*) que combina múltiples árboles de decisión.

En lugar de depender de un único árbol, utiliza numerosos árboles entrenados con variaciones de los datos y las características.

Posteriormente, combina sus resultados.

## 7.1. Funcionamiento

Cada árbol produce una predicción.

En clasificación, las predicciones se combinan para obtener una categoría final.

También pueden estimarse probabilidades mediante la combinación de las estimaciones de los árboles.

## 7.2. Ventajas

- Puede capturar relaciones complejas.
- Generalmente es más estable que un árbol individual.
- Reduce determinadas formas de sobreajuste.
- Funciona bien con numerosos problemas tabulares.
- Permite estimar medidas de importancia de variables.

## 7.3. Limitaciones

- Es menos interpretable que un árbol individual.
- Puede requerir más recursos.
- No garantiza superar a modelos más sencillos.
- Las medidas de importancia requieren interpretación cuidadosa.

### Hiperparámetros habituales

- `n_estimators`: cantidad de árboles.
- `max_depth`: profundidad máxima.
- `max_features`: cantidad de características consideradas en las divisiones.
- `min_samples_leaf`: mínimo de observaciones por hoja.

---

# 8. Support Vector Machine (SVM)

**Support Vector Machine** es una familia de algoritmos utilizada para clasificación.

Su objetivo consiste en encontrar una frontera de decisión que separe categorías.

## 8.1. Funcionamiento conceptual

En problemas linealmente separables, SVM busca una frontera que maximice el margen entre categorías.

También puede utilizar funciones kernel para representar fronteras no lineales.

## 8.2. Ventajas

- Puede funcionar bien en espacios de muchas dimensiones.
- Permite utilizar diferentes kernels.
- Puede representar relaciones no lineales.

## 8.3. Limitaciones

- Puede requerir escalado.
- La selección de hiperparámetros es importante.
- Puede resultar costoso con datasets grandes.
- Su interpretación puede ser compleja.

### Hiperparámetros habituales

- `C`: controla la regularización.
- `kernel`: define el tipo de transformación utilizada.
- `gamma`: influye en determinados kernels, como RBF.

---

# 9. K-Nearest Neighbors (KNN)

**K-Nearest Neighbors** clasifica observaciones utilizando la información de ejemplos cercanos.

La idea principal es que observaciones similares pueden pertenecer a categorías similares.

## 9.1. Funcionamiento

Para clasificar una nueva observación:

1. Calcula distancias respecto de ejemplos conocidos.
2. Identifica los `k` vecinos más cercanos.
3. Combina sus categorías para producir una clasificación.

## 9.2. Ventajas

- Conceptualmente sencillo.
- No requiere construir un modelo paramétrico complejo.
- Puede representar fronteras no lineales.

## 9.3. Limitaciones

- Es sensible a la escala de las variables.
- Puede resultar costoso durante la predicción.
- Su desempeño depende de la distancia utilizada.
- Puede verse afectado por características irrelevantes.

---

# 10. Naive Bayes

**Naive Bayes** es una familia de clasificadores probabilísticos basados en el teorema de Bayes.

Utiliza una suposición simplificadora de independencia condicional entre características.

## 10.1. Aplicaciones

Puede utilizarse para:

- Clasificación de textos.
- Clasificación de documentos.
- Filtrado de mensajes.
- Determinados problemas tabulares.

## 10.2. Ventajas

- Sencillo y eficiente.
- Puede funcionar bien con muchas características.
- Resulta útil como modelo de referencia.

## 10.3. Limitaciones

- La suposición de independencia puede no cumplirse.
- Las probabilidades estimadas pueden requerir calibración.
- Puede ser superado por otros modelos según el problema.

---

# 11. Gradient Boosting

**Gradient Boosting** es una técnica de aprendizaje conjunto que construye modelos de manera secuencial.

Cada nuevo modelo intenta mejorar el resultado del conjunto anterior siguiendo una función de pérdida.

## 11.1. Características

- Puede representar relaciones complejas.
- Suele obtener buenos resultados con datos tabulares.
- Permite controlar numerosos hiperparámetros.
- Puede utilizar árboles de decisión como modelos base.

## 11.2. Implementaciones conocidas

- Gradient Boosting de Scikit-learn.
- XGBoost.
- LightGBM.
- CatBoost.

Estas implementaciones tienen características y requisitos diferentes.

## 11.3. Limitaciones

- Puede presentar sobreajuste.
- Requiere ajustar hiperparámetros.
- Puede resultar menos interpretable.
- No siempre supera a algoritmos más sencillos.

---

# 12. Redes neuronales para clasificación

Las **redes neuronales artificiales** utilizan capas de unidades computacionales que transforman información mediante parámetros aprendidos.

Pueden utilizarse para clasificación binaria, multiclase y multietiqueta.

## 12.1. Aplicaciones

- Clasificación de imágenes.
- Procesamiento de lenguaje natural.
- Reconocimiento de patrones.
- Clasificación de datos tabulares.

## 12.2. Ventajas

- Pueden aprender relaciones complejas.
- Permiten trabajar con diferentes tipos de datos.
- Son fundamentales en numerosos sistemas modernos de inteligencia artificial.

## 12.3. Limitaciones

- Pueden requerir grandes cantidades de datos.
- Su entrenamiento puede ser costoso.
- Requieren ajustar numerosos parámetros.
- Su interpretación puede resultar difícil.

En problemas tabulares tradicionales, modelos más sencillos pueden ofrecer resultados competitivos.

---

# 13. Comparación de algoritmos

| Algoritmo | Interpretabilidad | Relaciones no lineales | Característica principal |
|---|---|---|---|
| Logistic Regression | Alta | Con transformaciones | Modelo lineal probabilístico. |
| Decision Tree | Alta en árboles pequeños | Sí | Reglas de decisión. |
| Random Forest | Media-baja | Sí | Conjunto de árboles. |
| SVM | Media-baja | Según kernel | Fronteras de decisión. |
| KNN | Media | Sí | Vecinos cercanos. |
| Naive Bayes | Media | Según variante | Modelo probabilístico. |
| Gradient Boosting | Media-baja | Sí | Aprendizaje secuencial. |
| Redes neuronales | Generalmente baja | Sí | Representaciones aprendidas. |

La complejidad del algoritmo no determina automáticamente su calidad.

**Un modelo sencillo puede resultar más apropiado que uno complejo cuando ofrece resultados suficientes y mayor facilidad de interpretación.**

---

# 14. Proceso de entrenamiento de un clasificador

El desarrollo de un modelo de clasificación comprende diferentes etapas.

## 14.1. Definir el problema

Debemos establecer:

- Qué categoría queremos predecir.
- Qué significa cada clase.
- Cuándo se realizará la predicción.
- Qué decisiones utilizarán los resultados.
- Qué consecuencias tendrán los errores.

## 14.2. Obtener y comprender los datos

Necesitamos revisar:

- Origen.
- Calidad.
- Cobertura.
- Distribución de categorías.
- Variables disponibles.
- Posibles sesgos.

## 14.3. Preparar los datos

La preparación puede incluir:

- Tratamiento de valores faltantes.
- Eliminación de duplicados.
- Corrección de inconsistencias.
- Codificación de variables categóricas.
- Escalado cuando corresponda.
- Selección de características.

Las transformaciones que aprenden estadísticas deben ajustarse exclusivamente con datos de entrenamiento.

## 14.4. Separar entrenamiento y prueba

Una separación habitual puede ser:

- 80 % entrenamiento.
- 20 % prueba.

También podemos utilizar validación cruzada o conjuntos de validación.

La proporción depende del problema y de la cantidad de datos.

En clasificación, puede resultar apropiada una separación estratificada para conservar proporciones similares de las categorías.

Cuando existen datos temporales o registros relacionados, debemos utilizar una estrategia de separación que respete esas características.

## 14.5. Entrenar

El algoritmo utiliza ejemplos etiquetados para aprender patrones.

## 14.6. Evaluar

El modelo se evalúa utilizando datos que no participaron en el ajuste.

## 14.7. Comparar

Podemos entrenar diferentes algoritmos y comparar sus resultados utilizando criterios consistentes.

---

# 15. Matriz de confusión

La **matriz de confusión (Confusion Matrix)** permite comparar las categorías reales con las predicciones realizadas por un modelo.

En clasificación binaria encontramos cuatro resultados.

| | Predicho positivo | Predicho negativo |
|---|---|---|
| **Real positivo** | True Positive (TP) | False Negative (FN) |
| **Real negativo** | False Positive (FP) | True Negative (TN) |

### True Positive (TP)

El modelo predice correctamente un caso positivo.

Ejemplo: predice incumplimiento y el préstamo efectivamente incumple.

### True Negative (TN)

El modelo predice correctamente un caso negativo.

Ejemplo: predice ausencia de incumplimiento y el préstamo no incumple.

### False Positive (FP)

El modelo predice incorrectamente un caso positivo.

Ejemplo: predice incumplimiento, pero el préstamo no incumple.

### False Negative (FN)

El modelo predice incorrectamente un caso negativo.

Ejemplo: predice ausencia de incumplimiento, pero el préstamo incumple.

**Los falsos positivos y falsos negativos pueden tener consecuencias muy diferentes para el negocio.**

---

# 16. Accuracy

**Accuracy** representa la proporción total de predicciones correctas.

Su fórmula es:

**Accuracy = (TP + TN) / (TP + TN + FP + FN)**

### Ejemplo

Supongamos que un modelo clasifica correctamente 930 de 1.000 préstamos.

**Accuracy = 93 %**

Esto significa que acertó el 93 % de las clasificaciones.

Sin embargo, no indica cómo se distribuyen los errores entre las categorías.

---

# 17. Precision

**Precision** mide qué proporción de las predicciones positivas fue correcta.

**Precision = TP / (TP + FP)**

### Ejemplo

Supongamos que el modelo identifica 70 préstamos como posibles incumplimientos.

De ellos, solamente 30 realmente incumplieron.

**Precision = 30 / 70 = 42,86 %**

Esto significa que aproximadamente el 42,86 % de las predicciones positivas fue correcto.

Precision resulta importante cuando los falsos positivos tienen consecuencias relevantes.

---

# 18. Recall

**Recall**, también denominado sensibilidad, mide qué proporción de los casos realmente positivos fue identificada.

**Recall = TP / (TP + FN)**

### Ejemplo

Supongamos que realmente ocurrieron 60 incumplimientos.

El modelo identificó correctamente 30.

**Recall = 30 / 60 = 50 %**

Esto significa que el modelo detectó solamente la mitad de los incumplimientos reales.

Recall resulta especialmente importante cuando los falsos negativos tienen consecuencias relevantes.

---

# 19. F1-score

El **F1-score** combina Precision y Recall mediante su media armónica.

**F1 = 2 × (Precision × Recall) / (Precision + Recall)**

### Ejemplo

Si tenemos:

- Precision = 42,86 %.
- Recall = 50 %.

Entonces:

**F1-score ≈ 46,15 %**

Esta métrica permite considerar conjuntamente ambas dimensiones.

Sin embargo, no incorpora directamente los costos económicos de los errores.

---

# 20. El problema de las clases desbalanceadas

Un dataset está desbalanceado cuando algunas categorías aparecen con mucha mayor frecuencia que otras.

### Ejemplo

Supongamos que tenemos:

- 9.900 préstamos sin incumplimiento.
- 100 préstamos con incumplimiento.

Un modelo que prediga siempre ausencia de incumplimiento obtendrá:

**Accuracy = 99 %**

Pero no identificará ningún incumplimiento.

Por eso, una exactitud elevada puede resultar engañosa.

En estos escenarios conviene analizar:

- Precision.
- Recall.
- F1-score.
- Matriz de confusión.
- Métricas basadas en curvas ROC o Precision-Recall, cuando corresponda.

---

# 21. Probabilidades y umbrales

Muchos clasificadores pueden producir puntuaciones o probabilidades estimadas.

Para convertirlas en categorías necesitamos aplicar un criterio de decisión.

Por ejemplo:

- Probabilidad inferior a 0,5 → Clase 0.
- Probabilidad igual o superior a 0,5 → Clase 1.

Pero el umbral puede modificarse.

### ¿Qué sucede al reducir el umbral?

En general:

- Aumenta la cantidad de casos clasificados como positivos.
- Puede aumentar Recall.
- También pueden aumentar los falsos positivos.

### ¿Qué sucede al aumentar el umbral?

En general:

- Disminuye la cantidad de predicciones positivas.
- Puede reducir los falsos positivos.
- También pueden aumentar los falsos negativos.

La selección del umbral debe considerar el objetivo y los costos de los errores.

No debería elegirse utilizando el conjunto de prueba final.

---

# 22. Sobreajuste y generalización

El **sobreajuste (Overfitting)** ocurre cuando un modelo aprende excesivamente las particularidades del conjunto de entrenamiento.

Puede obtener excelentes resultados sobre esos registros y comportarse mal frente a datos nuevos.

### Ejemplo

| Conjunto | Accuracy |
|---|---:|
| Entrenamiento | 99 % |
| Prueba | 72 % |

Esta diferencia podría indicar sobreajuste.

### Estrategias para reducirlo

- Limitar la complejidad.
- Aplicar regularización.
- Utilizar validación cruzada.
- Ajustar hiperparámetros.
- Obtener datos representativos.
- Revisar las características utilizadas.

También puede existir **Underfitting**, cuando el modelo es demasiado limitado para aprender los patrones relevantes.

---

# 23. Data Leakage

La **fuga de información (Data Leakage)** ocurre cuando información que no debería estar disponible influye indebidamente en el entrenamiento o la evaluación.

### Ejemplo bancario

Queremos predecir incumplimiento al momento de otorgar un préstamo.

Pero incluimos una variable que registra la fecha en que posteriormente ocurrió el incumplimiento.

El modelo estaría utilizando información futura.

Esto puede producir resultados artificialmente elevados.

### Prevención

- Definir el momento de predicción.
- Excluir información futura.
- Separar correctamente entrenamiento y prueba.
- Ajustar transformaciones solamente con entrenamiento.
- Evitar que registros relacionados contaminen la evaluación.

**Un modelo no debe aprender información que no estará disponible cuando tenga que realizar predicciones reales.**

---

# 24. Pipelines de clasificación

Un pipeline permite organizar de manera reproducible las operaciones necesarias para preparar datos y utilizar un modelo.

Puede incluir:

1. Selección de variables.
2. Tratamiento de valores faltantes.
3. Codificación de categorías.
4. Escalado.
5. Entrenamiento del clasificador.
6. Generación de predicciones.

En Python, Scikit-learn proporciona herramientas para construir pipelines.

Esto permite mantener consistencia entre entrenamiento y predicción.

También ayuda a reducir determinadas formas de fuga de información.

---

# 25. Clasificación asistida por inteligencia artificial

Los agentes de IA pueden colaborar durante diferentes etapas del desarrollo de clasificadores.

Por ejemplo:

- Identificar features y labels.
- Analizar distribuciones de clases.
- Proponer algoritmos.
- Generar código Python.
- Preparar datos.
- Entrenar modelos, cuando disponen de herramientas de ejecución.
- Calcular métricas.
- Construir matrices de confusión.
- Comparar resultados.
- Explicar errores.

## 25.1. El agente Analyst

El agente Analyst de Microsoft 365 Copilot puede asistir en tareas de análisis de datos.

Dependiendo de las capacidades habilitadas, puede colaborar en la generación y ejecución de código para analizar información.

Sin embargo, debemos verificar que los procedimientos realmente se ejecuten sobre los datos correctos.

No debemos asumir que todas las bibliotecas o algoritmos estarán disponibles en cualquier configuración.

## 25.2. Código reutilizable

Cuando el código generado está disponible, podemos:

- Examinar las bibliotecas utilizadas.
- Revisar las transformaciones.
- Comprender el entrenamiento.
- Analizar las métricas.
- Conservar scripts.
- Adaptar procedimientos a otros entornos.

El código debe revisarse y probarse antes de reutilizarse en procesos productivos.

---

# 26. Clasificación y decisiones de negocio

Un modelo puede presentar excelentes métricas y, sin embargo, resultar inadecuado para el negocio.

Supongamos que desarrollamos un clasificador de riesgo crediticio.

Antes de utilizarlo debemos comprender:

- Qué decisiones apoyará.
- Quién interpretará los resultados.
- Qué consecuencias tienen los falsos positivos.
- Qué consecuencias tienen los falsos negativos.
- Qué información adicional se necesita.
- Cómo se validará su comportamiento.
- Qué restricciones operativas y regulatorias existen.

La evaluación técnica es necesaria, pero no suficiente.

**El mejor modelo no es necesariamente el que obtiene mayor Accuracy, sino aquel cuyo desempeño resulta adecuado para el problema y las consecuencias de sus errores.**

En aplicaciones financieras, los resultados requieren además validación, supervisión humana y controles de gobernanza apropiados.

---

# 27. Conclusiones

La clasificación es una de las principales técnicas de aprendizaje supervisado.

Permite aprender patrones a partir de ejemplos etiquetados para clasificar nuevas observaciones.

Entre sus algoritmos más conocidos encontramos:

- Logistic Regression.
- Decision Tree.
- Random Forest.
- Support Vector Machine.
- K-Nearest Neighbors.
- Naive Bayes.
- Gradient Boosting.
- Redes neuronales.

Cada algoritmo presenta características, ventajas y limitaciones diferentes.

La evaluación requiere analizar métricas como:

- Accuracy.
- Precision.
- Recall.
- F1-score.

También debemos comprender la matriz de confusión, el desbalance de clases, el sobreajuste y la fuga de información.

La inteligencia artificial puede ayudarnos a desarrollar y comparar clasificadores, pero no reemplaza la necesidad de comprender los datos ni de validar los resultados.

**El objetivo no es construir el clasificador más complejo, sino desarrollar un modelo confiable que contribuya a resolver un problema real.**

---

# Conceptos clave

- **Clasificación:** predicción de categorías.
- **Clasificación binaria:** dos categorías posibles.
- **Clasificación multiclase:** más de dos categorías excluyentes.
- **Clasificación multietiqueta:** varias categorías simultáneas.
- **Feature:** variable de entrada.
- **Label:** variable objetivo.
- **Logistic Regression:** algoritmo de clasificación probabilística.
- **Decision Tree:** árbol de decisión.
- **Random Forest:** conjunto de árboles.
- **SVM:** Support Vector Machine.
- **KNN:** K-Nearest Neighbors.
- **Naive Bayes:** clasificador probabilístico.
- **Gradient Boosting:** aprendizaje conjunto secuencial.
- **Matriz de confusión:** comparación entre categorías reales y predichas.
- **Accuracy:** proporción total de aciertos.
- **Precision:** proporción de predicciones positivas correctas.
- **Recall:** proporción de positivos reales identificados.
- **F1-score:** media armónica de Precision y Recall.
- **Overfitting:** sobreajuste.
- **Underfitting:** subajuste.
- **Data Leakage:** fuga de información.
- **Pipeline:** secuencia reproducible de operaciones.
- **Generalización:** capacidad de funcionar adecuadamente sobre nuevos datos.

---
