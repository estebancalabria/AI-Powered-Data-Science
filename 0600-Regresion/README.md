# Regresión en Machine Learning

## Objetivos de aprendizaje

Al finalizar este módulo, los participantes podrán:

- Comprender qué es la regresión en Machine Learning.
- Diferenciar regresión y clasificación.
- Identificar variables independientes (*features*) y variables objetivo numéricas (*target*).
- Conocer los principales algoritmos de regresión y sus características.
- Comprender las diferencias entre regresión lineal simple, múltiple y polinómica.
- Reconocer el papel de la regularización en Ridge, Lasso y Elastic Net.
- Comprender cómo funcionan los modelos de regresión basados en árboles.
- Describir el proceso de preparación, entrenamiento y evaluación.
- Interpretar las métricas MAE, MSE, RMSE y R².
- Analizar errores y residuos de predicción.
- Reconocer problemas de sobreajuste, subajuste y fuga de información.
- Comparar modelos según sus resultados y su utilidad para el negocio.
- Comprender cómo los agentes de IA pueden asistir en el desarrollo de modelos de regresión.

---

# 1. ¿Qué es la regresión?

La **regresión** es una técnica de aprendizaje supervisado utilizada para estimar valores numéricos a partir de un conjunto de características.

Durante el entrenamiento, el algoritmo aprende relaciones entre las variables de entrada y los valores que queremos estimar.

Posteriormente, utiliza esas relaciones para generar predicciones sobre nuevas observaciones.

### Ejemplos de regresión en instituciones financieras

- Estimar el volumen mensual de transacciones.
- Predecir ingresos por comisiones.
- Pronosticar costos operativos.
- Estimar la demanda de productos financieros.
- Predecir el saldo promedio de una cartera.
- Estimar la duración de determinados procesos.
- Pronosticar el volumen de operaciones de una sucursal.

En todos estos casos, el resultado esperado es un valor numérico.

**El objetivo de la regresión no es identificar una categoría, sino estimar una cantidad.**

## 1.1. Regresión versus clasificación

| Característica | Clasificación | Regresión |
|---|---|---|
| Objetivo | Predecir categorías. | Estimar valores numéricos. |
| Variable objetivo | Categórica. | Numérica. |
| Ejemplo | ¿Incumplirá un préstamo? | ¿Cuántas operaciones se realizarán? |
| Resultado | Clase o categoría. | Cantidad numérica. |
| Algoritmos | Logistic Regression, Decision Tree Classifier, Random Forest Classifier. | Linear Regression, Decision Tree Regressor, Random Forest Regressor. |
| Métricas | Accuracy, Precision, Recall, F1-score. | MAE, MSE, RMSE, R². |

Es importante recordar que **Logistic Regression**, a pesar de su nombre, es un algoritmo utilizado habitualmente para clasificación.

---

# 2. Features y variable objetivo

En un problema de regresión necesitamos identificar las características utilizadas como entradas y el valor que queremos estimar.

## 2.1. Features

Las **features** son las variables independientes utilizadas por el modelo.

Generalmente se representan mediante `X`.

Supongamos que queremos estimar el volumen mensual de operaciones de una sucursal bancaria.

Podríamos utilizar:

- Cantidad de clientes activos.
- Cantidad de días hábiles.
- Volumen de operaciones del mes anterior.
- Cantidad de productos activos.
- Antigüedad de la sucursal.
- Actividad comercial histórica.

Estas variables contienen información que podría ayudar a estimar el resultado.

## 2.2. Target

La **variable objetivo** representa el valor numérico que queremos predecir.

Generalmente se representa mediante `y`.

En nuestro ejemplo:

`y = VolumenMensualOperaciones`

El modelo intenta aprender una función que relacione las características de entrada con el resultado.

De manera conceptual:

**y = f(X)**

Donde:

- `X` representa las features.
- `f` representa la relación aprendida.
- `y` representa el valor que queremos estimar.

## 2.3. Definición del objetivo

Antes de entrenar debemos definir:

- Qué valor queremos estimar.
- En qué unidad se expresa.
- Para qué período realizaremos la predicción.
- En qué momento estarán disponibles las features.
- Qué decisiones utilizarán el resultado.

Por ejemplo, no es lo mismo estimar el volumen de operaciones del mes actual que pronosticar el volumen del próximo trimestre.

**Una variable objetivo mal definida puede producir modelos técnicamente correctos que no responden al problema real.**

---

# 3. ¿Cómo funciona un modelo de regresión?

El proceso general consiste en utilizar ejemplos históricos para aprender relaciones entre variables.

Supongamos que disponemos de información sobre diferentes sucursales bancarias.

Para cada sucursal y período conocemos:

- Cantidad de clientes activos.
- Días hábiles.
- Volumen histórico.
- Volumen real de operaciones.

Durante el entrenamiento, el algoritmo utiliza estos ejemplos para ajustar un modelo.

Posteriormente, recibe nuevas características y produce una estimación.

## 3.1. Entrenamiento

El algoritmo ajusta sus parámetros utilizando ejemplos con valores objetivo conocidos.

## 3.2. Predicción

Una vez entrenado, el modelo recibe nuevas características y genera un valor estimado.

## 3.3. Evaluación

Comparamos las predicciones con los valores reales para medir los errores.

**Una predicción es una estimación, no una certeza.**

El objetivo de la evaluación es comprender qué tan confiables resultan esas estimaciones y cuáles son sus limitaciones.

---

# 4. Principales algoritmos de regresión

Existen diferentes algoritmos para resolver problemas de regresión.

Algunos representan relaciones lineales y otros permiten aprender patrones más complejos.

Entre los más conocidos encontramos:

- Linear Regression.
- Polynomial Regression.
- Ridge Regression.
- Lasso Regression.
- Elastic Net.
- Decision Tree Regressor.
- Random Forest Regressor.
- Gradient Boosting Regressor.
- Support Vector Regression.
- K-Nearest Neighbors Regressor.
- Redes neuronales.

No existe un algoritmo universalmente superior.

La elección depende de los datos, la complejidad del problema, los recursos disponibles y los requisitos del negocio.

---

# 5. Regresión lineal simple

La **regresión lineal simple** busca representar la relación entre una variable independiente y una variable objetivo mediante una línea recta.

Su ecuación es:

**y = β₀ + β₁x**

Donde:

- `y`: valor estimado.
- `x`: variable independiente.
- `β₀`: intercepto.
- `β₁`: coeficiente de la variable independiente.

## 5.1. Funcionamiento conceptual

El algoritmo ajusta una línea que intenta representar la relación observada entre las variables.

Habitualmente se utiliza el método de mínimos cuadrados, que busca minimizar la suma de los errores elevados al cuadrado.

## 5.2. Ejemplo bancario

Supongamos que queremos estimar el volumen mensual de operaciones a partir de la cantidad de clientes activos.

Un modelo hipotético podría producir:

**VolumenEstimado = 500 + 12 × ClientesActivos**

Para una sucursal con 1.000 clientes activos:

**VolumenEstimado = 12.500 operaciones**

Los coeficientes son ilustrativos.

En un proyecto real, se obtienen durante el entrenamiento.

## 5.3. Ventajas

- Es sencilla de comprender.
- Permite interpretar coeficientes.
- Tiene bajo costo computacional.
- Puede funcionar como modelo de referencia.
- Facilita la explicación de relaciones lineales.

## 5.4. Limitaciones

- No representa adecuadamente todas las relaciones no lineales.
- Puede verse afectada por valores extremos.
- Puede producir estimaciones poco razonables fuera del rango observado.
- Depende de la calidad y pertinencia de las variables.

Una relación estadística entre variables no demuestra causalidad.

---

# 6. Regresión lineal múltiple

La **regresión lineal múltiple** utiliza dos o más variables independientes para estimar una variable objetivo.

Su expresión general es:

**y = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ**

Cada coeficiente representa una relación lineal asociada con una variable, manteniendo constantes las demás características del modelo.

## 6.1. Ejemplo bancario

Queremos estimar el volumen mensual de operaciones utilizando:

- Cantidad de clientes activos.
- Días hábiles.
- Volumen del mes anterior.
- Cantidad de productos activos.

El algoritmo aprende coeficientes para combinar estas características.

## 6.2. Ventajas

- Permite utilizar múltiples variables.
- Es relativamente interpretable.
- Puede representar relaciones lineales entre varias características.
- Constituye una referencia útil para comparar modelos más complejos.

## 6.3. Multicolinealidad

La **multicolinealidad** aparece cuando algunas variables independientes presentan relaciones lineales fuertes entre sí.

Por ejemplo:

- Cantidad de clientes activos.
- Cantidad de cuentas activas.

Estas variables podrían estar altamente correlacionadas.

La multicolinealidad puede dificultar la interpretación y estabilidad de los coeficientes.

No necesariamente impide realizar predicciones, pero debe considerarse durante el análisis.

---

# 7. Regresión polinómica

La **regresión polinómica** permite representar determinadas relaciones no lineales mediante términos de mayor grado.

Por ejemplo:

**y = β₀ + β₁x + β₂x²**

Aunque incorpora términos polinómicos, continúa siendo lineal respecto de sus coeficientes.

## 7.1. ¿Cuándo utilizarla?

Puede resultar útil cuando observamos una relación curva entre variables.

Por ejemplo, el volumen de operaciones podría crecer con la cantidad de clientes, pero no mantener una relación estrictamente lineal.

## 7.2. Ventajas

- Permite representar determinadas relaciones no lineales.
- Conserva una estructura matemática relativamente sencilla.
- Puede mejorar el ajuste cuando una línea recta resulta insuficiente.

## 7.3. Limitaciones

- Los polinomios de grado elevado pueden producir sobreajuste.
- La extrapolación puede generar resultados poco razonables.
- La complejidad aumenta con el número de variables y términos.

---

# 8. Ridge Regression

**Ridge Regression** es una variante de regresión lineal que incorpora regularización L2.

La regularización agrega una penalización para controlar la magnitud de los coeficientes.

## 8.1. ¿Para qué sirve?

Puede ayudar a:

- Reducir la complejidad efectiva del modelo.
- Mejorar la estabilidad de los coeficientes.
- Controlar determinadas formas de sobreajuste.
- Trabajar con variables correlacionadas.

## 8.2. Características

- Reduce la magnitud de los coeficientes.
- Generalmente no lleva coeficientes exactamente a cero.
- Utiliza un parámetro de regularización, habitualmente denominado `alpha`.

Un valor de regularización mayor produce una penalización más intensa.

Sin embargo, una regularización excesiva puede generar subajuste.

---

# 9. Lasso Regression

**Lasso Regression** utiliza regularización L1.

A diferencia de Ridge, puede reducir determinados coeficientes exactamente a cero.

Esto permite que el modelo descarte algunas características.

## 9.1. Ventajas

- Controla la complejidad.
- Puede contribuir a seleccionar variables.
- Puede producir modelos más sencillos.
- Resulta útil cuando existen muchas características candidatas.

## 9.2. Limitaciones

- Puede seleccionar variables de manera inestable cuando existen características muy correlacionadas.
- Requiere ajustar la intensidad de regularización.
- Una penalización excesiva puede eliminar información útil.

---

# 10. Elastic Net

**Elastic Net** combina regularización L1 y L2.

Busca aprovechar características de Ridge y Lasso.

Puede resultar útil cuando tenemos:

- Muchas variables.
- Características correlacionadas.
- Necesidad de controlar complejidad.
- Interés en reducir la cantidad de variables utilizadas.

## 10.1. Comparación

| Característica | Ridge | Lasso | Elastic Net |
|---|---|---|---|
| Regularización | L2 | L1 | L1 + L2 |
| Reduce coeficientes | Sí | Sí | Sí |
| Puede llevar coeficientes a cero | Generalmente no | Sí | Sí |
| Selección de variables | No directamente | Sí | Sí |
| Uso habitual | Estabilidad | Selección | Combinación de ambos enfoques |

---

# 11. Árboles de decisión para regresión

Un **Decision Tree Regressor** utiliza una estructura de árbol para dividir los datos según sus características.

A diferencia de un árbol de clasificación, produce valores numéricos.

## 11.1. Funcionamiento conceptual

El algoritmo divide los datos en grupos con valores objetivo relativamente similares.

Por ejemplo, podría utilizar:

- Cantidad de clientes activos.
- Volumen histórico.
- Días hábiles.

Cada región final del árbol produce una estimación numérica.

## 11.2. Ventajas

- Puede representar relaciones no lineales.
- No requiere escalado de variables.
- Puede capturar interacciones.
- Los árboles pequeños pueden interpretarse mediante reglas.

## 11.3. Limitaciones

- Puede presentar sobreajuste.
- Es sensible a cambios en los datos.
- Produce predicciones constantes dentro de sus regiones finales.
- No extrapola naturalmente tendencias fuera de los valores observados.

### Hiperparámetros habituales

- `max_depth`.
- `min_samples_split`.
- `min_samples_leaf`.

Estos parámetros permiten controlar la complejidad del árbol.

---

# 12. Random Forest Regressor

**Random Forest** es un algoritmo de aprendizaje conjunto (*ensemble learning*) que combina múltiples árboles de decisión.

Cada árbol se entrena utilizando variaciones de los datos y las características disponibles.

En regresión, las predicciones suelen combinarse mediante un promedio.

## 12.1. Ventajas

- Puede capturar relaciones no lineales.
- Generalmente es más estable que un árbol individual.
- Puede representar interacciones complejas.
- Suele funcionar bien con datos tabulares.

## 12.2. Limitaciones

- Es menos interpretable que una regresión lineal.
- Puede requerir más recursos computacionales.
- No extrapola naturalmente fuera de los patrones observados.
- No garantiza superar a modelos más sencillos.

### Hiperparámetros habituales

- `n_estimators`: cantidad de árboles.
- `max_depth`: profundidad máxima.
- `max_features`: cantidad de características consideradas.
- `min_samples_leaf`: mínimo de observaciones por hoja.

---

# 13. Gradient Boosting Regressor

**Gradient Boosting** es una técnica de aprendizaje conjunto que construye modelos de manera secuencial.

Cada nuevo modelo intenta mejorar el resultado del conjunto anterior siguiendo una función de pérdida.

## 13.1. Características

- Puede representar relaciones complejas.
- Suele obtener buenos resultados con datos tabulares.
- Permite ajustar numerosos hiperparámetros.
- Puede utilizar árboles de decisión como modelos base.

## 13.2. Implementaciones conocidas

- Gradient Boosting de Scikit-learn.
- XGBoost.
- LightGBM.
- CatBoost.

Estas implementaciones presentan diferencias de funcionamiento y rendimiento.

## 13.3. Limitaciones

- Puede presentar sobreajuste.
- Requiere ajustar cuidadosamente sus parámetros.
- Puede resultar computacionalmente costoso.
- Su interpretación puede ser compleja.

---

# 14. Support Vector Regression (SVR)

**Support Vector Regression** adapta conceptos de Support Vector Machines a problemas de regresión.

Busca una función que aproxime los valores objetivo considerando un margen de tolerancia para los errores.

## 14.1. Características

- Puede representar relaciones lineales y no lineales.
- Permite utilizar funciones kernel.
- Puede funcionar bien en determinados problemas con numerosas características.

## 14.2. Limitaciones

- Es sensible a la escala de las variables.
- Puede ser costoso con datasets grandes.
- Requiere ajustar hiperparámetros.
- Puede resultar menos interpretable que una regresión lineal.

### Hiperparámetros habituales

- `C`: controla la regularización.
- `epsilon`: define el margen de tolerancia.
- `kernel`: determina la función utilizada para representar relaciones.

---

# 15. K-Nearest Neighbors Regressor

**K-Nearest Neighbors (KNN)** también puede utilizarse para regresión.

En lugar de predecir una categoría, estima un valor numérico utilizando observaciones cercanas.

## 15.1. Funcionamiento

Para una nueva observación:

1. Calcula distancias respecto de ejemplos conocidos.
2. Identifica los `k` vecinos más cercanos.
3. Combina sus valores objetivo, habitualmente mediante un promedio.

## 15.2. Ventajas

- Conceptualmente sencillo.
- Puede representar relaciones no lineales.
- No requiere aprender una función paramétrica compleja.

## 15.3. Limitaciones

- Es sensible a la escala.
- Puede resultar costoso durante la predicción.
- Depende de la distancia utilizada.
- Puede verse afectado por variables irrelevantes.

---

# 16. Redes neuronales para regresión

Las **redes neuronales artificiales** también pueden utilizarse para estimar valores numéricos.

Durante el entrenamiento ajustan parámetros para aprender relaciones entre características y resultados.

## 16.1. Aplicaciones

- Predicción de demanda.
- Estimación de valores.
- Pronósticos.
- Modelado de relaciones complejas.

## 16.2. Ventajas

- Pueden aprender relaciones no lineales complejas.
- Permiten trabajar con diferentes tipos de datos.
- Pueden representar numerosas interacciones.

## 16.3. Limitaciones

- Pueden requerir más datos.
- Su entrenamiento puede ser costoso.
- Requieren ajustar numerosos parámetros.
- Su interpretación puede resultar difícil.

En problemas tabulares tradicionales, modelos más sencillos pueden ofrecer resultados competitivos.

---

# 17. Comparación de algoritmos de regresión

| Algoritmo | Interpretabilidad | Relaciones no lineales | Característica principal |
|---|---|---|---|
| Linear Regression | Alta | No directamente | Modelo lineal sencillo. |
| Polynomial Regression | Media | Sí | Incorpora términos polinómicos. |
| Ridge | Alta | No directamente | Regularización L2. |
| Lasso | Alta | No directamente | Regularización L1. |
| Elastic Net | Alta | No directamente | Combina L1 y L2. |
| Decision Tree | Media-alta en árboles pequeños | Sí | Reglas de decisión. |
| Random Forest | Media-baja | Sí | Conjunto de árboles. |
| Gradient Boosting | Media-baja | Sí | Aprendizaje secuencial. |
| SVR | Media-baja | Según kernel | Márgenes y funciones kernel. |
| KNN Regressor | Media | Sí | Vecinos cercanos. |
| Redes neuronales | Generalmente baja | Sí | Representaciones aprendidas. |

**Un algoritmo más complejo no garantiza mejores predicciones.**

La selección debe realizarse mediante evaluación y comparación.

---

# 18. Proceso de entrenamiento de un modelo de regresión

El desarrollo de un modelo de regresión comprende diferentes etapas.

## 18.1. Definir el problema

Debemos identificar:

- Qué valor queremos estimar.
- Para qué período.
- Qué información estará disponible.
- Qué decisiones utilizarán los resultados.
- Qué consecuencias tendrán los errores.

## 18.2. Obtener y comprender los datos

Necesitamos revisar:

- Origen.
- Calidad.
- Cobertura.
- Distribuciones.
- Variables disponibles.
- Posibles valores extremos.

## 18.3. Preparar los datos

La preparación puede incluir:

- Tratamiento de valores faltantes.
- Eliminación de duplicados.
- Corrección de inconsistencias.
- Codificación de variables categóricas.
- Escalado cuando corresponda.
- Creación de características.

Las transformaciones que aprenden estadísticas deben ajustarse exclusivamente utilizando los datos de entrenamiento.

## 18.4. Separar entrenamiento y prueba

Una separación habitual puede ser:

- 80 % entrenamiento.
- 20 % prueba.

También podemos utilizar conjuntos de validación o validación cruzada.

La proporción depende del problema y de los datos disponibles.

En problemas temporales debemos respetar el orden cronológico.

## 18.5. Entrenar modelos

Podemos entrenar diferentes algoritmos utilizando los mismos datos de desarrollo.

## 18.6. Evaluar

Comparamos las predicciones con los valores reales mediante métricas apropiadas.

## 18.7. Comparar

Evaluamos los modelos utilizando criterios consistentes.

No debemos seleccionar un modelo utilizando repetidamente el conjunto de prueba final.

---

# 19. ¿Qué es el error de predicción?

En regresión, el error representa la diferencia entre el valor real y el valor estimado.

**Error = Valor real - Valor predicho**

### Ejemplo

- Valor real: 12.000 operaciones.
- Valor predicho: 11.500 operaciones.

**Error = +500 operaciones**

El modelo subestimó el resultado.

Si hubiera predicho 12.500:

**Error = -500 operaciones**

El modelo habría sobreestimado el resultado.

El signo indica la dirección del error.

Para evaluar el desempeño general necesitamos medir también su magnitud.

---

# 20. Mean Absolute Error (MAE)

El **MAE (Error Absoluto Medio)** representa el promedio de los valores absolutos de los errores.

Su fórmula es:

**MAE = (1/n) × Σ |Valor real - Valor predicho|**

## 20.1. Interpretación

Supongamos que obtenemos:

**MAE = 450 operaciones**

Esto significa que el error absoluto promedio es de 450 operaciones.

El MAE se expresa en las mismas unidades que la variable objetivo.

## 20.2. Ventajas

- Es fácil de interpretar.
- Utiliza las unidades originales.
- No eleva los errores al cuadrado.

## 20.3. Limitaciones

- No distingue entre sobreestimaciones y subestimaciones.
- No penaliza los errores grandes tan intensamente como MSE o RMSE.
- No describe por sí solo la distribución de errores.

---

# 21. Mean Squared Error (MSE)

El **MSE (Error Cuadrático Medio)** representa el promedio de los errores elevados al cuadrado.

**MSE = (1/n) × Σ (Valor real - Valor predicho)²**

## 21.1. Interpretación

Al elevar los errores al cuadrado, los errores grandes reciben una penalización mayor.

Por ejemplo:

- Error de 10 → error cuadrático de 100.
- Error de 100 → error cuadrático de 10.000.

## 21.2. Limitación

El resultado se expresa en unidades al cuadrado.

Por eso, puede resultar menos intuitivo para comunicar resultados de negocio.

---

# 22. Root Mean Squared Error (RMSE)

El **RMSE (Raíz del Error Cuadrático Medio)** es la raíz cuadrada del MSE.

**RMSE = √MSE**

El resultado vuelve a expresarse en las unidades originales.

## 22.1. Interpretación

Supongamos que obtenemos:

**RMSE = 720 operaciones**

Esto representa una medida del tamaño de los errores que otorga mayor peso a las desviaciones grandes.

No significa que todos los errores sean de 720 operaciones.

## 22.2. Comparación entre MAE y RMSE

| Característica | MAE | RMSE |
|---|---|---|
| Mide | Error absoluto promedio. | Raíz del error cuadrático promedio. |
| Unidad | Igual a la variable objetivo. | Igual a la variable objetivo. |
| Sensibilidad a errores grandes | Menor. | Mayor. |
| Interpretación | Más directa. | Destaca errores elevados. |

### Ejemplo

| Modelo | MAE | RMSE |
|---|---:|---:|
| A | 400 | 900 |
| B | 450 | 600 |

El modelo A presenta menor error absoluto promedio.

El modelo B presenta menor RMSE.

Esto podría indicar que el modelo A comete algunos errores especialmente grandes.

La elección depende de qué errores resultan más importantes para el negocio.

---

# 23. Coeficiente de determinación (R²)

El **R²** compara el error cuadrático del modelo con el de una referencia basada en la media de los valores reales.

Su fórmula habitual es:

**R² = 1 - (Suma de errores cuadrados / Suma total de cuadrados)**

## 23.1. Interpretación

- `R² = 1`: predicciones perfectas.
- `R² = 0`: desempeño equivalente a predecir la media observada.
- `R² < 0`: desempeño inferior al de esa referencia.

Un R² elevado puede indicar un buen ajuste.

Sin embargo, no garantiza que el modelo sea adecuado para el negocio.

## 23.2. Limitaciones

- No expresa directamente el tamaño de los errores.
- No demuestra causalidad.
- Puede resultar engañoso si se interpreta de manera aislada.
- Depende del contexto y de los datos evaluados.

---

# 24. Análisis de residuos

Los **residuos** son las diferencias entre los valores observados y las predicciones.

Analizarlos permite investigar errores sistemáticos.

## 24.1. ¿Qué podemos observar?

- Errores que aumentan con el valor predicho.
- Tendencias no capturadas.
- Valores extremos.
- Diferencias entre segmentos.
- Patrones temporales.

### Ejemplo bancario

Un modelo podría estimar correctamente el volumen de operaciones de sucursales pequeñas, pero subestimar sistemáticamente el volumen de las sucursales más grandes.

Una métrica global podría ocultar ese comportamiento.

## 24.2. Visualizaciones habituales

- Valores reales versus predichos.
- Residuos versus predicciones.
- Histograma de residuos.
- Errores por segmento.
- Evolución temporal de los errores.

Estas visualizaciones complementan las métricas numéricas.

---

# 25. Sobreajuste y generalización

El **sobreajuste (Overfitting)** ocurre cuando un modelo aprende excesivamente las particularidades del conjunto de entrenamiento.

Puede obtener resultados excelentes sobre esos registros y comportarse mal frente a nuevas observaciones.

### Ejemplo

| Conjunto | MAE |
|---|---:|
| Entrenamiento | 100 |
| Prueba | 850 |

Esta diferencia podría indicar sobreajuste.

### Estrategias para reducirlo

- Limitar complejidad.
- Aplicar regularización.
- Utilizar validación cruzada.
- Ajustar hiperparámetros.
- Obtener datos representativos.
- Revisar las características.

También puede existir **Underfitting**, cuando el modelo es demasiado limitado para aprender las relaciones relevantes.

---

# 26. Data Leakage

La **fuga de información (Data Leakage)** ocurre cuando información que no debería estar disponible influye indebidamente en el entrenamiento o la evaluación.

### Ejemplo bancario

Queremos predecir el volumen de operaciones del próximo mes.

Pero incluimos como feature el volumen real de ese mismo mes.

El modelo estaría utilizando información futura.

Esto podría producir métricas artificialmente elevadas.

### Prevención

- Definir el momento de predicción.
- Excluir información futura.
- Separar correctamente entrenamiento y prueba.
- Ajustar transformaciones solamente con entrenamiento.
- Respetar el orden temporal cuando corresponda.

**Un modelo no debe utilizar información que no estará disponible cuando tenga que realizar predicciones reales.**

---

# 27. Pipelines de regresión

Un pipeline permite organizar de manera reproducible las operaciones necesarias para preparar datos y utilizar un modelo.

Puede incluir:

1. Selección de variables.
2. Tratamiento de valores faltantes.
3. Codificación de categorías.
4. Escalado.
5. Entrenamiento del regresor.
6. Generación de predicciones.

En Python, Scikit-learn proporciona herramientas para construir pipelines.

Esto permite mantener consistencia entre entrenamiento y predicción.

También ayuda a reducir determinadas formas de fuga de información.

---

# 28. Regresión asistida por inteligencia artificial

Los agentes de IA pueden colaborar durante diferentes etapas del desarrollo de modelos de regresión.

Por ejemplo:

- Identificar features y target.
- Analizar distribuciones.
- Proponer algoritmos.
- Generar código Python.
- Preparar datos.
- Entrenar modelos, cuando disponen de herramientas de ejecución.
- Calcular métricas.
- Analizar residuos.
- Comparar resultados.
- Explicar errores.

## 28.1. El agente Analyst

El agente Analyst de Microsoft 365 Copilot puede asistir en tareas de análisis de datos.

Dependiendo de las capacidades habilitadas, puede colaborar en la generación y ejecución de código para analizar información.

Sin embargo, debemos verificar que los procedimientos realmente se ejecuten sobre los datos correctos.

No debemos asumir que todas las bibliotecas o algoritmos estarán disponibles en cualquier configuración.

## 28.2. Código reutilizable

Cuando el código generado está disponible, podemos:

- Examinar las bibliotecas utilizadas.
- Revisar las transformaciones.
- Comprender el entrenamiento.
- Analizar las métricas.
- Conservar scripts.
- Adaptar procedimientos a otros entornos.

El código debe revisarse y probarse antes de reutilizarse en procesos productivos.

---

# 29. Regresión y decisiones de negocio

Un modelo puede presentar métricas favorables y, sin embargo, resultar inadecuado para el negocio.

Supongamos que desarrollamos un modelo para estimar el volumen mensual de operaciones de una sucursal.

Antes de utilizarlo debemos comprender:

- Qué decisiones apoyará.
- Quién interpretará las predicciones.
- Qué consecuencias tiene sobreestimar.
- Qué consecuencias tiene subestimar.
- Qué nivel de error resulta aceptable.
- Cómo se integrará en los procesos.
- Cómo se monitoreará su comportamiento.

Por ejemplo:

**Subestimar la demanda** podría provocar falta de capacidad operativa.

**Sobreestimarla** podría producir asignaciones innecesarias de recursos.

Por eso, el mejor modelo no es necesariamente el que obtiene el menor error promedio.

También debemos considerar la distribución de errores y sus consecuencias.

---

# 30. Conclusiones

La regresión es una de las principales técnicas de aprendizaje supervisado.

Permite aprender relaciones entre variables para estimar valores numéricos.

Entre sus algoritmos más conocidos encontramos:

- Linear Regression.
- Polynomial Regression.
- Ridge.
- Lasso.
- Elastic Net.
- Decision Tree Regressor.
- Random Forest Regressor.
- Gradient Boosting Regressor.
- Support Vector Regression.
- K-Nearest Neighbors Regressor.
- Redes neuronales.

Cada algoritmo presenta características, ventajas y limitaciones diferentes.

La evaluación requiere analizar métricas como:

- MAE.
- MSE.
- RMSE.
- R².

También debemos comprender el comportamiento de los residuos, el sobreajuste y la fuga de información.

La inteligencia artificial puede ayudarnos a desarrollar y comparar modelos, pero no reemplaza la necesidad de comprender los datos ni de validar los resultados.

**El objetivo no es construir el regresor más complejo, sino desarrollar un modelo que produzca estimaciones suficientemente confiables para apoyar decisiones reales.**

---

# Conceptos clave

- **Regresión:** estimación de valores numéricos.
- **Feature:** variable de entrada.
- **Target:** variable objetivo numérica.
- **Linear Regression:** regresión lineal.
- **Polynomial Regression:** regresión polinómica.
- **Ridge:** regularización L2.
- **Lasso:** regularización L1.
- **Elastic Net:** combinación de regularización L1 y L2.
- **Decision Tree Regressor:** árbol de regresión.
- **Random Forest Regressor:** conjunto de árboles.
- **Gradient Boosting:** aprendizaje conjunto secuencial.
- **SVR:** Support Vector Regression.
- **KNN Regressor:** regresión basada en vecinos cercanos.
- **MAE:** error absoluto medio.
- **MSE:** error cuadrático medio.
- **RMSE:** raíz del error cuadrático medio.
- **R²:** coeficiente de determinación.
- **Residuo:** diferencia entre valor real y predicho.
- **Overfitting:** sobreajuste.
- **Underfitting:** subajuste.
- **Data Leakage:** fuga de información.
- **Pipeline:** secuencia reproducible de operaciones.
- **Generalización:** capacidad de funcionar adecuadamente sobre nuevos datos.

---
