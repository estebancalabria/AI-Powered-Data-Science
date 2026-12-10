# Machine Learning

## Objetivos de aprendizaje

Al finalizar este módulo, los participantes podrán:

- Comprender qué es Machine Learning y su relación con la ciencia de datos y la inteligencia artificial.
- Diferenciar el análisis exploratorio de datos (EDA) del modelado predictivo.
- Distinguir entre aprendizaje supervisado y no supervisado.
- Identificar los principales tipos de problemas de Machine Learning.
- Reconocer los algoritmos más utilizados para clasificación, regresión, clustering y detección de anomalías.
- Comprender las diferencias entre algoritmos, modelos y pipelines.
- Describir las etapas del ciclo de vida de un proyecto de Machine Learning.
- Identificar features y variables objetivo.
- Comprender la importancia de la limpieza y preparación de datos.
- Diferenciar conjuntos de entrenamiento, validación y prueba.
- Reconocer problemas de sobreajuste, subajuste y fuga de información.
- Interpretar las principales métricas de evaluación.
- Comprender cómo los agentes de IA pueden asistir durante el desarrollo de soluciones de Machine Learning.

---

# 1. ¿Qué es Machine Learning?

El **Machine Learning (aprendizaje automático)** es una rama de la inteligencia artificial que desarrolla métodos capaces de aprender patrones a partir de datos.

En lugar de programar explícitamente todas las reglas necesarias para resolver un problema, utilizamos algoritmos que ajustan sus parámetros mediante ejemplos.

El resultado de ese proceso es un modelo que puede utilizarse para realizar predicciones, clasificaciones, agrupamientos u otras tareas.

Por ejemplo, en una institución financiera podemos utilizar información histórica para:

- Estimar la probabilidad de incumplimiento crediticio.
- Predecir el volumen de operaciones.
- Identificar grupos de clientes con comportamientos similares.
- Detectar transacciones inusuales.
- Estimar la demanda de determinados productos.
- Anticipar posibles abandonos de clientes.

El objetivo no es simplemente encontrar patrones.

**El propósito es construir modelos capaces de producir resultados útiles para una tarea definida.**

## 1.1. Machine Learning y programación tradicional

En la programación tradicional, el desarrollador define explícitamente las reglas que debe ejecutar el sistema.

Por ejemplo, podríamos establecer:

- Si una operación supera determinado importe, marcarla para revisión.
- Si una cuenta presenta saldo negativo, generar una alerta.
- Si un cliente supera determinada cantidad de días de atraso, clasificarlo en una categoría.

Estas reglas son definidas manualmente.

En Machine Learning, en cambio, utilizamos datos para que un algoritmo aprenda relaciones que pueden resultar difíciles de expresar mediante reglas explícitas.

Por ejemplo, un modelo podría aprender patrones asociados con el incumplimiento crediticio a partir de registros históricos.

Esto no significa que Machine Learning sea siempre superior a las reglas tradicionales.

En muchos problemas, una solución basada en reglas puede ser más sencilla, económica, transparente y adecuada.

**La elección de Machine Learning debe justificarse por el problema que queremos resolver.**

---

# 2. Diferencias entre EDA y Machine Learning

El Análisis Exploratorio de Datos y Machine Learning forman parte del proceso de ciencia de datos, pero tienen objetivos diferentes.

| Característica | EDA | Machine Learning |
|---|---|---|
| Objetivo | Comprender los datos. | Aprender patrones para realizar una tarea. |
| Pregunta principal | ¿Qué observamos en los datos? | ¿Qué podemos estimar o identificar en nuevos casos? |
| Técnicas | Estadística descriptiva y visualización. | Algoritmos de aprendizaje. |
| Resultados | Hallazgos, patrones e hipótesis. | Modelos, predicciones o estructuras identificadas. |
| Evaluación | Coherencia y validez de los hallazgos. | Desempeño según la tarea y capacidad de generalización. |

### Ejemplo bancario

Supongamos que disponemos de información histórica sobre préstamos.

**Durante EDA:**

Investigamos:

- Distribución de los importes.
- Antigüedad de los clientes.
- Niveles de endeudamiento.
- Frecuencia de atrasos.
- Relaciones entre variables.

**Durante Machine Learning:**

Podemos utilizar características disponibles al momento de evaluar una solicitud para construir un modelo que estime la probabilidad de incumplimiento durante un período definido.

El EDA permite comprender los datos.

Machine Learning utiliza patrones aprendidos para realizar una tarea específica.

Ambas actividades se complementan.

---

# 3. Tipos de aprendizaje automático

Existen diferentes enfoques de Machine Learning.

Los dos principales que estudiaremos son:

1. Aprendizaje supervisado.
2. Aprendizaje no supervisado.

También existen otros enfoques, como el aprendizaje por refuerzo y el aprendizaje semisupervisado.

## 3.1. Aprendizaje supervisado

En el **aprendizaje supervisado**, los ejemplos utilizados para entrenar el modelo incluyen una variable objetivo conocida.

El algoritmo aprende relaciones entre las características de entrada y el resultado que queremos estimar.

Por ejemplo, podemos disponer de registros históricos de préstamos con información sobre:

- Ingresos.
- Monto solicitado.
- Endeudamiento.
- Antigüedad laboral.
- Historial de atrasos.
- Incumplimiento posterior.

La variable de incumplimiento representa el resultado conocido que queremos aprender a estimar.

Los principales problemas supervisados son:

- Clasificación.
- Regresión.

## 3.2. Aprendizaje no supervisado

En el **aprendizaje no supervisado**, los datos no incluyen una variable objetivo explícita para la tarea.

El algoritmo intenta descubrir estructuras o patrones.

Por ejemplo, podemos analizar clientes bancarios según:

- Frecuencia de operaciones.
- Saldo promedio.
- Cantidad de productos.
- Uso de canales digitales.
- Volumen de transacciones.

Un algoritmo podría identificar grupos de clientes con comportamientos similares.

No le indicamos previamente a qué grupo pertenece cada cliente.

El algoritmo descubre una estructura a partir de las características disponibles.

Entre las aplicaciones habituales encontramos:

- Clustering.
- Reducción de dimensionalidad.
- Determinadas técnicas de detección de anomalías.

---

# 4. Clasificación

La **clasificación** es un problema de aprendizaje supervisado cuyo objetivo es predecir una categoría.

Por ejemplo:

- Incumplimiento: Sí / No.
- Abandono de cliente: Sí / No.
- Solicitud: Categoría A / B / C.
- Operación: Requiere revisión / No requiere revisión.

## 4.1. Clasificación binaria

La clasificación binaria utiliza dos categorías.

Por ejemplo:

`Incumplimiento = 0 / 1`

Donde:

- `0`: no se produjo incumplimiento.
- `1`: se produjo incumplimiento.

El modelo aprende a partir de ejemplos históricos y puede utilizarse para estimar el resultado de nuevos casos.

## 4.2. Clasificación multiclase

La clasificación multiclase utiliza más de dos categorías.

Por ejemplo, un sistema podría clasificar solicitudes en:

- Categoría A.
- Categoría B.
- Categoría C.

Estas categorías deben estar definidas claramente y corresponder a un problema apropiado para el aprendizaje supervisado.

## 4.3. Algoritmos habituales de clasificación

| Algoritmo | Descripción |
|---|---|
| Regresión logística | Modelo utilizado frecuentemente para clasificación binaria. |
| Árbol de decisión | Construye reglas de decisión a partir de las características. |
| Random Forest | Combina múltiples árboles de decisión. |
| Support Vector Machine (SVM) | Busca separar categorías mediante fronteras de decisión. |
| K-Nearest Neighbors (KNN) | Clasifica según observaciones cercanas. |
| Gradient Boosting | Combina modelos secuencialmente para mejorar el desempeño. |
| Redes neuronales | Aprenden representaciones mediante capas de unidades computacionales. |

No existe un algoritmo universalmente superior.

La selección depende de los datos, el objetivo, las restricciones y los requisitos de interpretación.

### Ejemplo: riesgo crediticio

Una institución financiera podría desarrollar un modelo para estimar la probabilidad de incumplimiento de un préstamo.

Las entradas podrían incluir:

- Ingreso mensual.
- Porcentaje de endeudamiento.
- Antigüedad laboral.
- Historial de atrasos.
- Monto del préstamo.

La variable objetivo sería el incumplimiento observado durante un período definido.

El resultado podría utilizarse como información de apoyo dentro de un proceso de evaluación crediticia.

Sin embargo, el modelo no debería convertirse automáticamente en una decisión sin considerar validación, explicabilidad, gobernanza y las normas aplicables.

---

# 5. Regresión

La **regresión** es un problema de aprendizaje supervisado cuyo objetivo es estimar un valor numérico.

A diferencia de la clasificación, no buscamos predecir una categoría.

Buscamos estimar una cantidad.

### Ejemplos bancarios

- Estimar el volumen mensual de transacciones.
- Predecir el importe de depósitos.
- Estimar la demanda de determinados productos.
- Pronosticar costos operativos.
- Estimar ingresos por comisiones.

## 5.1. Algoritmos habituales de regresión

| Algoritmo | Descripción |
|---|---|
| Regresión lineal | Modela una relación lineal entre variables. |
| Ridge Regression | Regresión lineal con regularización L2. |
| Lasso Regression | Regresión lineal con regularización L1. |
| Árbol de regresión | Estima valores mediante divisiones de los datos. |
| Random Forest Regressor | Combina múltiples árboles de regresión. |
| Gradient Boosting Regressor | Construye modelos secuenciales para reducir errores. |
| Support Vector Regression (SVR) | Adaptación de SVM para estimar valores numéricos. |
| Redes neuronales | Pueden aprender relaciones complejas entre entradas y resultados. |

### Ejemplo

Supongamos que queremos estimar el volumen mensual de operaciones de una sucursal.

Podemos utilizar variables como:

- Cantidad de clientes activos.
- Volumen histórico.
- Estacionalidad.
- Cantidad de días hábiles.
- Actividad comercial.

El modelo intenta aprender relaciones que permitan estimar el volumen correspondiente a nuevos períodos.

En este escenario, debemos prestar especial atención al orden temporal de los datos.

No sería correcto entrenar utilizando información futura para evaluar predicciones correspondientes al pasado.

---

# 6. Clustering

El **clustering o agrupamiento** es una técnica de aprendizaje no supervisado utilizada para identificar grupos de observaciones similares.

A diferencia de la clasificación, no partimos de categorías conocidas.

El algoritmo intenta descubrir grupos a partir de las características de los datos.

### Ejemplo bancario

Podemos analizar clientes según:

- Cantidad de productos.
- Saldo promedio.
- Frecuencia de operaciones.
- Uso de canales digitales.
- Volumen transaccional.

El algoritmo podría identificar grupos con comportamientos diferentes.

Posteriormente, los especialistas del negocio deben interpretar si esos grupos tienen significado y utilidad.

## 6.1. Algoritmos habituales de clustering

| Algoritmo | Descripción |
|---|---|
| K-Means | Agrupa observaciones alrededor de centroides. |
| DBSCAN | Identifica grupos basados en densidad y puede señalar ruido. |
| Clustering jerárquico | Construye agrupamientos organizados jerárquicamente. |
| Gaussian Mixture Models | Modela los datos mediante una combinación probabilística de distribuciones. |

### Consideraciones importantes

Los resultados del clustering dependen de:

- Las variables seleccionadas.
- Las escalas de medición.
- La distancia o similitud utilizada.
- Los parámetros del algoritmo.
- La estructura real de los datos.

Por ejemplo, si combinamos ingresos expresados en miles con cantidades de productos expresadas entre uno y cinco, las diferencias de escala pueden influir considerablemente en determinados algoritmos.

Por eso, la normalización o estandarización puede resultar necesaria.

**Un grupo identificado matemáticamente no representa automáticamente un segmento de negocio útil.**

---

# 7. Detección de anomalías

La **detección de anomalías (Anomaly Detection)** busca identificar observaciones que se apartan de los patrones considerados habituales.

Puede abordarse mediante diferentes enfoques:

- Supervisados.
- No supervisados.
- Semisupervisados.

La elección depende de la disponibilidad de ejemplos etiquetados y de la naturaleza del problema.

### Ejemplos bancarios

- Operaciones con importes extraordinarios.
- Actividad transaccional fuera de patrones habituales.
- Cambios abruptos en la frecuencia de operaciones.
- Comportamientos poco frecuentes en determinados segmentos.

## 7.1. Algoritmos habituales

| Algoritmo | Descripción |
|---|---|
| Isolation Forest | Identifica observaciones que pueden aislarse mediante pocas particiones aleatorias. |
| Local Outlier Factor (LOF) | Compara la densidad local de una observación con la de sus vecinos. |
| One-Class SVM | Aprende una región que representa el comportamiento considerado habitual. |
| DBSCAN | Puede identificar observaciones que no pertenecen a grupos densos. |
| Autoencoders | Redes neuronales que pueden utilizar errores de reconstrucción como señales de anomalía. |

### Anomalía no significa fraude

Una transacción inusual no es necesariamente fraudulenta.

Podría corresponder a:

- Una operación legítima excepcional.
- Un cambio de comportamiento.
- Un error de registro.
- Una operación poco frecuente.

La detección de anomalías permite identificar casos que merecen investigación.

**No demuestra automáticamente que exista una actividad fraudulenta.**

---

# 8. Algoritmos, modelos y parámetros

Es importante diferenciar tres conceptos.

## 8.1. Algoritmo

Un algoritmo es un procedimiento que define cómo realizar una tarea.

En Machine Learning, puede utilizarse para aprender patrones a partir de datos.

Ejemplos:

- Regresión logística.
- Random Forest.
- K-Means.
- Isolation Forest.

## 8.2. Modelo

Un modelo es el resultado de aplicar un procedimiento de aprendizaje a determinados datos.

Por ejemplo, Random Forest es una familia de algoritmos.

Un Random Forest entrenado con un dataset específico es un modelo concreto.

## 8.3. Parámetros

Los parámetros son valores que el modelo aprende durante el entrenamiento.

Por ejemplo, los coeficientes de una regresión lineal.

## 8.4. Hiperparámetros

Los hiperparámetros son configuraciones que controlan el proceso de aprendizaje.

Ejemplos:

- Profundidad máxima de un árbol.
- Cantidad de árboles en Random Forest.
- Número de grupos en K-Means.
- Intensidad de regularización.

Estos valores no se aprenden de la misma manera que los parámetros del modelo.

Habitualmente se seleccionan mediante experimentación y evaluación.

---

# 9. Features y variable objetivo

En Machine Learning, las **features** son las características utilizadas como entradas de un modelo.

La **variable objetivo (target)** representa el resultado que queremos predecir en un problema supervisado.

### Ejemplo

Supongamos que queremos estimar incumplimiento crediticio.

| Variable | Función |
|---|---|
| Ingreso mensual | Feature |
| Porcentaje de endeudamiento | Feature |
| Antigüedad laboral | Feature |
| Historial de atrasos | Feature |
| Monto del préstamo | Feature |
| Incumplimiento | Target |

Las features suelen representarse mediante `X`.

La variable objetivo suele representarse mediante `y`.

Por ejemplo:

`X = [Ingreso, Endeudamiento, Antigüedad, Atrasos, Monto]`

`y = Incumplimiento`

### Importancia de la definición del objetivo

Antes de entrenar, necesitamos definir exactamente qué significa el resultado.

Por ejemplo:

¿Qué significa incumplimiento?

¿Un atraso de un día?

¿Un atraso superior a treinta días?

¿Un atraso superior a noventa días?

¿Durante qué período?

Una definición ambigua puede producir modelos técnicamente correctos que no responden a la necesidad real.

---

# 10. El proceso completo de Machine Learning

Un proyecto de Machine Learning comprende diferentes etapas.

No consiste simplemente en seleccionar un algoritmo y ejecutar el entrenamiento.

Un proceso habitual incluye:

1. Definir el problema.
2. Definir la variable objetivo y las métricas.
3. Obtener y comprender los datos.
4. Realizar análisis exploratorio.
5. Diseñar la separación de datos.
6. Limpiar y preparar la información.
7. Seleccionar y transformar features.
8. Entrenar modelos.
9. Validar y ajustar.
10. Evaluar el modelo final.
11. Interpretar los resultados.
12. Desplegar, monitorear y mantener la solución, cuando corresponda.

Estas etapas pueden repetirse durante el desarrollo.

## 10.1. Definición del problema

El primer paso consiste en comprender qué queremos resolver.

Debemos identificar:

- La necesidad del negocio.
- La tarea de Machine Learning.
- Los datos disponibles.
- Los usuarios de los resultados.
- Las consecuencias de los errores.
- Los criterios de éxito.

No debemos comenzar seleccionando un algoritmo.

**Primero definimos el problema; después elegimos la técnica.**

## 10.2. Obtención y comprensión de datos

Necesitamos conocer:

- Origen de los datos.
- Período de cobertura.
- Población representada.
- Definición de variables.
- Calidad de los registros.
- Restricciones de utilización.

También debemos investigar si los datos representan adecuadamente los casos sobre los que posteriormente utilizaremos el modelo.

## 10.3. Análisis exploratorio

EDA permite comprender distribuciones, relaciones y posibles problemas.

Sin embargo, cuando ya existe una separación entre entrenamiento y prueba, debemos evitar utilizar información del conjunto de prueba para tomar decisiones que optimicen indirectamente el modelo.

Las decisiones de modelado deben basarse principalmente en los datos de desarrollo.

---

# 11. Limpieza y preparación de datos

Los algoritmos necesitan recibir información en formatos apropiados.

Los datos reales pueden contener errores, valores faltantes, duplicados e inconsistencias.

Por eso, la preparación constituye una etapa fundamental.

## 11.1. Valores faltantes

Podemos encontrar registros con información incompleta.

Algunas estrategias incluyen:

- Eliminar registros cuando esté justificado.
- Reemplazar valores mediante estadísticas.
- Utilizar métodos de imputación.
- Incorporar indicadores de ausencia de información.

La estrategia depende del significado de los datos y de la naturaleza del problema.

## 11.2. Duplicados

Los duplicados pueden distorsionar el aprendizaje.

Sin embargo, no todos los registros similares son duplicados.

Es necesario comprender qué representa cada observación.

## 11.3. Variables categóricas

Muchos algoritmos requieren entradas numéricas.

Por eso, algunas variables categóricas deben transformarse.

Una técnica habitual es **One-Hot Encoding**, que representa categorías mediante indicadores binarios.

## 11.4. Escalado de variables

Algunos algoritmos son sensibles a las diferencias de escala.

Por ejemplo, podemos tener:

- Edad: valores entre 20 y 70.
- Ingresos: valores entre 1.000 y 20.000.
- Cantidad de productos: valores entre 1 y 8.

En determinados algoritmos, los valores de mayor escala pueden influir excesivamente.

Entre las técnicas habituales encontramos:

**Normalización Min-Max**

Transforma los valores a un intervalo definido, frecuentemente entre 0 y 1.

**Estandarización**

Transforma los datos utilizando la media y la desviación estándar.

La necesidad de escalado depende del algoritmo.

Por ejemplo, los árboles de decisión suelen ser menos sensibles a estas diferencias que los métodos basados en distancias.

## 11.5. Feature Engineering

El **Feature Engineering** consiste en crear o transformar variables para representar mejor la información relevante.

Por ejemplo, a partir de:

- Fecha de apertura.
- Fecha de evaluación.

Podemos calcular:

- Antigüedad del cliente.

O a partir de:

- Deuda mensual.
- Ingreso mensual.

Podemos calcular una relación de endeudamiento.

Las nuevas variables deben construirse utilizando información que realmente estará disponible cuando el modelo realice sus predicciones.

---

# 12. Separación de datos: entrenamiento, validación y prueba

Una de las prácticas fundamentales de Machine Learning consiste en separar los datos para evaluar correctamente el desempeño del modelo.

Si utilizamos los mismos registros para entrenar y evaluar, podemos obtener resultados excesivamente optimistas.

El modelo podría haber aprendido particularidades de esos registros sin desarrollar una capacidad adecuada para generalizar.

Por eso, habitualmente distinguimos tres conjuntos.

## 12.1. Training Set

El **conjunto de entrenamiento** contiene los ejemplos utilizados para ajustar los parámetros del modelo.

El algoritmo aprende patrones a partir de estos datos.

## 12.2. Validation Set

El **conjunto de validación** se utiliza durante el desarrollo para comparar alternativas y seleccionar configuraciones.

Por ejemplo:

- Elegir algoritmos.
- Ajustar hiperparámetros.
- Seleccionar características.
- Comparar estrategias de preparación.

También puede utilizarse validación cruzada sobre los datos de entrenamiento.

## 12.3. Test Set

El **conjunto de prueba** se reserva para realizar una evaluación final sobre datos que no participaron en el ajuste ni en la selección del modelo.

Su objetivo es estimar cómo podría comportarse el modelo frente a observaciones no utilizadas durante el desarrollo.

### Ejemplo de separación

Supongamos que tenemos 10.000 registros.

Una posible distribución sería:

| Conjunto | Porcentaje | Registros |
|---|---:|---:|
| Entrenamiento | 70 % | 7.000 |
| Validación | 15 % | 1.500 |
| Prueba | 15 % | 1.500 |
| **Total** | **100 %** | **10.000** |

Esta distribución es solamente ilustrativa.

No existe una proporción universalmente correcta.

La separación depende del tamaño del dataset, la naturaleza del problema y el método de evaluación.

### Consideraciones importantes

**Datos temporales**

Si queremos predecir eventos futuros, normalmente debemos respetar el orden temporal.

No corresponde utilizar información futura para entrenar un modelo que será evaluado sobre eventos anteriores.

**Registros relacionados**

Si existen múltiples registros de un mismo cliente, debemos considerar cómo separarlos para evitar que información relacionada aparezca indebidamente en entrenamiento y prueba.

**Clases desbalanceadas**

En clasificación, puede resultar conveniente utilizar una separación estratificada para conservar proporciones similares de las categorías, cuando sea apropiado.

---

# 13. Data Leakage: fuga de información

El **Data Leakage** ocurre cuando información que no debería estar disponible durante el entrenamiento o la predicción influye indebidamente en el modelo.

Puede producir resultados aparentemente excelentes que no se mantienen en condiciones reales.

### Ejemplo bancario

Queremos predecir si un préstamo incumplirá durante los próximos doce meses.

Sin embargo, incluimos una variable que registra la cantidad de días de atraso acumulados después de ese período.

El modelo podría utilizar esa información para identificar fácilmente los incumplimientos.

Pero esa variable no estaría disponible cuando necesitamos realizar la predicción.

El resultado sería engañoso.

### Otro ejemplo: preparación antes de separar datos

Supongamos que calculamos la media de una variable utilizando todo el dataset y después dividimos los registros en entrenamiento y prueba.

En ese caso, la información del conjunto de prueba influyó sobre una transformación utilizada durante el entrenamiento.

Para evitarlo, las transformaciones que aprenden estadísticas de los datos deben ajustarse exclusivamente con los datos de entrenamiento.

Posteriormente, se aplican al conjunto de validación y prueba.

**Un modelo no debe aprender información que no estaría disponible en el momento real de utilización.**

---

# 14. Entrenamiento de modelos

El entrenamiento es el proceso mediante el cual un algoritmo ajusta los parámetros de un modelo utilizando datos.

Durante esta etapa, el algoritmo intenta encontrar relaciones que permitan realizar adecuadamente la tarea definida.

Por ejemplo, en una regresión lineal se ajustan coeficientes para relacionar variables de entrada con un valor objetivo.

En un árbol de decisión se construyen divisiones basadas en características de los datos.

En una red neuronal se ajustan numerosos parámetros mediante un procedimiento de optimización.

El entrenamiento no garantiza que el modelo haya aprendido patrones útiles para nuevos casos.

Por eso, necesitamos evaluarlo.

---

# 15. Sobreajuste y subajuste

Dos problemas habituales durante el entrenamiento son el sobreajuste y el subajuste.

## 15.1. Sobreajuste (Overfitting)

El sobreajuste ocurre cuando un modelo se adapta excesivamente a particularidades de los datos de entrenamiento.

Puede obtener resultados excelentes sobre esos registros, pero comportarse mal frente a nuevos casos.

### Ejemplo

Un modelo obtiene:

- Accuracy en entrenamiento: 99 %.
- Accuracy en prueba: 72 %.

Esta diferencia podría indicar sobreajuste, aunque es necesario investigar otras posibles causas.

### Estrategias habituales

- Reducir complejidad.
- Aplicar regularización.
- Utilizar validación cruzada.
- Obtener más datos representativos.
- Ajustar hiperparámetros.
- Revisar las características utilizadas.

## 15.2. Subajuste (Underfitting)

El subajuste ocurre cuando un modelo es demasiado limitado para capturar los patrones relevantes.

Puede presentar resultados deficientes tanto en entrenamiento como en prueba.

### Ejemplo

Un modelo obtiene:

- Accuracy en entrenamiento: 61 %.
- Accuracy en prueba: 60 %.

Esto podría indicar que el modelo no está capturando adecuadamente las relaciones necesarias.

Sin embargo, también debemos considerar la dificultad del problema y las características de los datos.

---

# 16. Evaluación de modelos de clasificación

En clasificación, las métricas permiten medir diferentes aspectos del comportamiento del modelo.

## 16.1. Matriz de confusión

La **matriz de confusión** compara las categorías reales con las predicciones.

En clasificación binaria encontramos:

- **Verdaderos positivos (TP):** casos positivos correctamente identificados.
- **Verdaderos negativos (TN):** casos negativos correctamente identificados.
- **Falsos positivos (FP):** casos negativos clasificados incorrectamente como positivos.
- **Falsos negativos (FN):** casos positivos clasificados incorrectamente como negativos.

### Ejemplo bancario

Supongamos que el resultado positivo representa incumplimiento.

Un falso positivo significa que el modelo identifica riesgo de incumplimiento en un caso que finalmente no incumple.

Un falso negativo significa que el modelo no identifica un incumplimiento que posteriormente ocurre.

Ambos errores pueden tener consecuencias diferentes.

Por eso, no siempre conviene optimizar la misma métrica.

## 16.2. Accuracy

Representa la proporción total de predicciones correctas.

**Accuracy = (TP + TN) / Total**

Puede resultar engañosa cuando las categorías están muy desbalanceadas.

## 16.3. Precision

Indica qué proporción de los casos clasificados como positivos realmente pertenece a la categoría positiva.

**Precision = TP / (TP + FP)**

## 16.4. Recall

Indica qué proporción de los casos realmente positivos fue identificada correctamente.

**Recall = TP / (TP + FN)**

## 16.5. F1-score

Combina Precision y Recall mediante su media armónica.

**F1 = 2 × (Precision × Recall) / (Precision + Recall)**

Es útil cuando necesitamos considerar conjuntamente ambas métricas.

### Ejemplo de clases desbalanceadas

Supongamos que tenemos 10.000 operaciones:

- 9.900 legítimas.
- 100 fraudulentas.

Un modelo que clasifique todas las operaciones como legítimas obtiene:

**Accuracy = 99 %**

Sin embargo, no identifica ninguna operación fraudulenta.

Por eso, la exactitud por sí sola no demuestra que el modelo sea útil.

La evaluación debe considerar el problema y las consecuencias de cada tipo de error.

---

# 17. Evaluación de modelos de regresión

En regresión necesitamos medir qué tan cerca se encuentran las predicciones de los valores reales.

## 17.1. Mean Absolute Error (MAE)

Representa el promedio de los errores absolutos.

Permite interpretar el error en las mismas unidades que la variable objetivo.

Por ejemplo, si predecimos importes monetarios, el MAE se expresa en unidades monetarias.

## 17.2. Mean Squared Error (MSE)

Representa el promedio de los errores elevados al cuadrado.

Penaliza especialmente los errores grandes.

## 17.3. Root Mean Squared Error (RMSE)

Es la raíz cuadrada del MSE.

Permite expresar el error nuevamente en las unidades originales.

## 17.4. Coeficiente de determinación (R²)

Mide el desempeño del modelo respecto de una referencia basada en la media de los valores observados, bajo su definición habitual.

Un valor cercano a 1 representa un ajuste elevado.

Un valor cercano a 0 indica un desempeño comparable con esa referencia.

También puede tomar valores negativos cuando el modelo presenta un desempeño inferior al de la referencia.

### Selección de métricas

No existe una métrica universalmente mejor.

La elección depende del problema.

Por ejemplo, si los errores grandes tienen consecuencias especialmente importantes, RMSE puede resultar útil.

Si queremos una medida más directamente interpretable del error promedio absoluto, MAE puede ser apropiada.

---

# 18. Evaluación de clustering y anomalías

Los problemas no supervisados requieren enfoques de evaluación diferentes.

## 18.1. Clustering

Podemos utilizar medidas como:

- Silhouette Score.
- Davies-Bouldin Index.
- Calinski-Harabasz Index.

Estas métricas ayudan a evaluar determinadas propiedades de los agrupamientos.

Sin embargo, un resultado estadístico favorable no garantiza que los grupos tengan utilidad para el negocio.

También necesitamos interpretar los segmentos y comprobar su estabilidad.

## 18.2. Detección de anomalías

Cuando disponemos de etiquetas confiables, podemos utilizar métricas de clasificación.

Por ejemplo:

- Precision.
- Recall.
- F1-score.

Cuando no existen etiquetas, la evaluación resulta más compleja.

Podemos analizar:

- Estabilidad de resultados.
- Coherencia con el dominio.
- Distribución de puntuaciones de anomalía.
- Revisión de casos por especialistas.
- Utilidad operativa de las alertas.

**Detectar observaciones inusuales no equivale automáticamente a identificar errores o fraude.**

---

# 19. ¿Qué es un pipeline de Machine Learning?

Un **pipeline** es una secuencia organizada de operaciones que permite procesar datos y ejecutar tareas de manera consistente y reproducible.

En Machine Learning, un pipeline puede incluir:

1. Selección de variables.
2. Tratamiento de valores faltantes.
3. Codificación de categorías.
4. Escalado de variables.
5. Transformaciones adicionales.
6. Entrenamiento del modelo.
7. Generación de predicciones.

### ¿Por qué utilizar pipelines?

Los pipelines permiten:

- Organizar el proceso.
- Reducir errores manuales.
- Reutilizar transformaciones.
- Mantener consistencia entre entrenamiento y predicción.
- Facilitar experimentación.
- Mejorar reproducibilidad.
- Reducir determinados riesgos de fuga de información.

### Ejemplo

Supongamos que desarrollamos un modelo de riesgo crediticio.

El pipeline podría:

1. Recibir los datos.
2. Completar valores faltantes.
3. Transformar variables categóricas.
4. Estandarizar determinadas variables.
5. Aplicar un modelo de clasificación.
6. Producir una probabilidad estimada.

Durante el entrenamiento, las transformaciones que aprenden estadísticas deben ajustarse utilizando únicamente los datos correspondientes.

Cuando procesamos nuevos casos, aplicamos las transformaciones ya aprendidas.

---

# 20. Pipelines de datos y pipelines de ML

Aunque están relacionados, no representan exactamente lo mismo.

## Pipeline de datos

Se concentra en adquirir, integrar, transformar y entregar información.

Puede incluir:

- Extracción de datos.
- Integración de fuentes.
- Validación.
- Limpieza.
- Transformación.
- Almacenamiento.

## Pipeline de Machine Learning

Se concentra en organizar las actividades necesarias para desarrollar y utilizar modelos.

Puede incluir:

- Preparación de features.
- Entrenamiento.
- Validación.
- Evaluación.
- Registro de modelos.
- Despliegue.
- Monitoreo.

En soluciones reales, ambos tipos de pipelines pueden formar parte de una arquitectura más amplia.

### Escalabilidad

Cuando una organización necesita trabajar con grandes volúmenes de información, también debe considerar:

- Automatización.
- Procesamiento distribuido.
- Infraestructura.
- Seguridad.
- Gobernanza.
- Versionado.
- Monitoreo.
- Recuperación ante errores.

Un modelo que funciona correctamente en un entorno experimental no necesariamente está preparado para operar en producción.

---

# 21. Introducción a Scikit-learn

**Scikit-learn** es una biblioteca de Python ampliamente utilizada para Machine Learning.

Proporciona herramientas para:

- Clasificación.
- Regresión.
- Clustering.
- Preprocesamiento.
- Selección de modelos.
- Evaluación.
- Construcción de pipelines.

Su interfaz utiliza convenciones comunes.

Por ejemplo:

- `fit()`: ajusta un modelo o transformación utilizando datos.
- `predict()`: genera predicciones.
- `transform()`: aplica una transformación aprendida.
- `fit_transform()`: ajusta y aplica una transformación.
- `Pipeline`: permite encadenar transformaciones y un estimador.

Estas convenciones ayudan a comprender cómo se organizan numerosos procesos de Machine Learning en Python.

No es necesario aprender toda la sintaxis de Scikit-learn para comprender los fundamentos.

Sin embargo, conocer estos conceptos facilita la interpretación del código generado por herramientas de IA.

La disponibilidad de Scikit-learn dentro de un agente depende de las capacidades y restricciones del entorno.

---

# 22. Machine Learning asistido por agentes de IA

La inteligencia artificial generativa puede colaborar durante diferentes etapas del proceso de Machine Learning.

Por ejemplo:

| Etapa | Asistencia posible de IA |
|---|---|
| Definición del problema | Ayudar a formular objetivos y preguntas. |
| Comprensión de datos | Explicar variables y sugerir exploraciones. |
| Preparación | Proponer transformaciones y generar código. |
| Selección de features | Sugerir características relevantes. |
| Selección de algoritmos | Explicar alternativas y sus limitaciones. |
| Entrenamiento | Generar código para ajustar modelos. |
| Evaluación | Explicar métricas e interpretar resultados. |
| Documentación | Ayudar a registrar procedimientos y decisiones. |

Estas capacidades dependen de las herramientas disponibles.

Un modelo de lenguaje puede explicar cómo entrenar un algoritmo sin necesariamente disponer de un entorno donde ejecutarlo.

Por eso, debemos diferenciar entre:

- Generación de explicaciones.
- Generación de código.
- Ejecución real del código.
- Entrenamiento efectivo de un modelo.
- Evaluación sobre datos de prueba.
- Despliegue productivo.

No son actividades equivalentes.

## 22.1. El agente Analyst

El agente Analyst de Microsoft 365 Copilot puede asistir en determinadas tareas de análisis de datos.

Cuando sus capacidades permiten generar y ejecutar código, podemos investigar los procedimientos utilizados.

Sin embargo, no debemos asumir que todas las bibliotecas o algoritmos estarán disponibles.

Tampoco debemos confundir un análisis ejecutado por un agente con un sistema productivo de Machine Learning.

## 22.2. El código como recurso reutilizable

Cuando podemos acceder al código generado por un agente, tenemos la oportunidad de:

- Revisarlo.
- Comprenderlo.
- Documentarlo.
- Modificarlo.
- Conservarlo.
- Reutilizarlo en entornos apropiados.

Esto permite combinar la facilidad de interacción mediante lenguaje natural con herramientas tradicionales de desarrollo.

El código generado debe revisarse y probarse antes de utilizarse en procesos reales.

---

# 23. El conocimiento del negocio y la utilidad de los modelos

Un modelo técnicamente correcto no garantiza que una organización pueda obtener valor de él.

Antes de desarrollar una solución debemos comprender:

- Qué problema queremos resolver.
- Quién utilizará los resultados.
- Qué decisiones se tomarán.
- Qué información estará disponible.
- Qué consecuencias tienen los errores.
- Cómo se integrará la solución.
- Cómo mediremos su impacto.

### Ejemplo

Supongamos que construimos un modelo para identificar clientes con riesgo de abandono.

El modelo puede obtener excelentes métricas.

Pero todavía necesitamos responder:

- ¿Quién utilizará las predicciones?
- ¿Con qué anticipación se necesitan?
- ¿Qué acciones pueden realizarse?
- ¿Cuál es el costo de intervenir?
- ¿Cómo mediremos el resultado?

Sin estas respuestas, el modelo puede no generar valor.

**El éxito de Machine Learning no consiste solamente en entrenar modelos precisos, sino en construir soluciones que permitan mejorar decisiones reales.**

---

# 24. Conclusiones

Machine Learning permite desarrollar modelos que aprenden patrones a partir de datos.

Sus aplicaciones incluyen clasificación, regresión, clustering y detección de anomalías.

Sin embargo, construir una solución requiere mucho más que seleccionar un algoritmo.

Necesitamos:

1. Comprender el problema.
2. Obtener datos apropiados.
3. Explorar y preparar la información.
4. Definir features y objetivos.
5. Separar correctamente los datos.
6. Entrenar modelos.
7. Validar y ajustar.
8. Evaluar resultados.
9. Interpretar las predicciones.
10. Integrar y monitorear las soluciones cuando corresponda.

La calidad de los datos, la prevención del sobreajuste y la selección de métricas son fundamentales.

Los pipelines permiten organizar procesos reproducibles y reducir errores.

La inteligencia artificial puede asistirnos durante numerosas etapas, pero no reemplaza la necesidad de comprender los métodos ni de validar sus resultados.

**El objetivo no es construir el modelo más complejo, sino desarrollar una solución confiable, comprensible y útil para el problema que necesitamos resolver.**

---

# Conceptos clave

- **Machine Learning:** aprendizaje de patrones a partir de datos.
- **Aprendizaje supervisado:** entrenamiento con una variable objetivo conocida.
- **Aprendizaje no supervisado:** identificación de estructuras sin una variable objetivo explícita.
- **Clasificación:** predicción de categorías.
- **Regresión:** estimación de valores numéricos.
- **Clustering:** agrupamiento de observaciones similares.
- **Detección de anomalías:** identificación de observaciones inusuales.
- **Feature:** variable utilizada como entrada del modelo.
- **Target:** variable objetivo.
- **Algoritmo:** procedimiento utilizado para aprender patrones.
- **Modelo:** resultado de aplicar un procedimiento de aprendizaje a datos.
- **Parámetro:** valor aprendido durante el entrenamiento.
- **Hiperparámetro:** configuración del procedimiento de aprendizaje.
- **Training Set:** conjunto de entrenamiento.
- **Validation Set:** conjunto de validación.
- **Test Set:** conjunto de prueba.
- **Overfitting:** sobreajuste.
- **Underfitting:** subajuste.
- **Data Leakage:** fuga de información.
- **Feature Engineering:** creación y transformación de características.
- **Pipeline:** secuencia organizada y reproducible de operaciones.
- **Scikit-learn:** biblioteca de Python para Machine Learning.
- **Generalización:** capacidad de un modelo para funcionar adecuadamente sobre nuevos datos.

-
