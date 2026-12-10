# Laboratorio: Predicción del Volumen de Operaciones Bancarias mediante Regresión

## Objetivos

En este laboratorio utilizaremos el agente **Analyst de Microsoft 365 Copilot** para desarrollar y comparar modelos de regresión.

Al finalizar, podremos:

- Identificar features y una variable objetivo numérica.
- Entrenar diferentes algoritmos de regresión.
- Generar predicciones sobre nuevos datos.
- Comparar predicciones con resultados reales.
- Calcular e interpretar MAE, RMSE y R².
- Analizar los errores de predicción.
- Comparar algoritmos y seleccionar un modelo según su desempeño.
- Comprender cómo la inteligencia artificial puede asistir en el desarrollo de modelos predictivos.

**Duración estimada:** 35-45 minutos.

---

# Escenario

Una institución financiera necesita mejorar la planificación de sus recursos operativos.

El banco cuenta con diferentes sucursales que procesan miles de operaciones mensuales.

La cantidad de operaciones varía según:

- La cantidad de clientes activos.
- Los días hábiles.
- La actividad histórica.
- La cantidad de productos activos.
- Las características de cada sucursal.

El equipo de ciencia de datos quiere investigar si es posible estimar el volumen mensual de operaciones utilizando Machine Learning.

Nuestro objetivo será desarrollar diferentes modelos de regresión y comprobar qué tan bien pueden predecir la actividad de las sucursales.

---

# Archivos del laboratorio

Utilizaremos dos libros de Excel.

## Archivo 1: Datos históricos

**Archivo:** `Operaciones_Bancarias_Historico.xlsx`

Contiene registros históricos de actividad mensual de diferentes sucursales.

| Columna | Descripción |
|---|---|
| `ID_Registro` | Identificador del registro. |
| `Sucursal` | Identificador de la sucursal. |
| `Mes` | Período de referencia. |
| `ClientesActivos` | Cantidad de clientes activos. |
| `DiasHabiles` | Cantidad de días hábiles. |
| `OperacionesMesAnterior` | Volumen de operaciones del mes anterior. |
| `CantidadEmpleados` | Cantidad de empleados. |
| `ProductosActivos` | Cantidad de productos financieros activos. |
| `OperacionesMensuales` | Volumen real de operaciones del mes. |

La variable `OperacionesMensuales` será nuestro **target**.

Los demás campos contienen información que puede utilizarse para construir características predictivas, excepto los identificadores.

## Archivo 2: Datos del período de evaluación

**Archivo:** `Operaciones_Bancarias_Real.xlsx`

Contiene registros de períodos posteriores a los utilizados durante el entrenamiento.

Incluye las mismas columnas que el archivo histórico.

Sin embargo, durante la predicción utilizaremos solamente las características de entrada.

La columna `OperacionesMensuales` contiene el resultado real y deberá mantenerse fuera del proceso de predicción.

**Este segundo archivo nos permitirá comprobar qué tan cerca estuvieron nuestras estimaciones de los resultados reales.**

Todos los datos son sintéticos y se utilizarán exclusivamente con fines educativos.

---

# Paso 1. Explorar los datos históricos

1. Abrí Microsoft 365 Copilot.
2. Seleccioná el agente **Analyst**.
3. Adjuntá `Operaciones_Bancarias_Historico.xlsx`.
4. Utilizá el siguiente prompt.

### Prompt 1: Exploración inicial

> Analizá el archivo Excel adjunto.
>
> Contiene información histórica sobre el volumen mensual de operaciones de diferentes sucursales bancarias.
>
> Realizá una exploración inicial:
>
> 1. Identificá las columnas y sus tipos de datos.
> 2. Mostrá la cantidad de registros.
> 3. Identificá las sucursales y períodos disponibles.
> 4. Detectá valores faltantes.
> 5. Calculá estadísticas descriptivas de OperacionesMensuales.
> 6. Identificá las variables numéricas disponibles.
>
> Explicá brevemente qué información contiene el dataset.
>
> No entrenes ningún modelo todavía.

### Análisis

Observá:

- ¿Cuántos registros tenemos?
- ¿Cuál es el volumen promedio de operaciones?
- ¿Existen diferencias importantes entre sucursales?
- ¿Qué variables podrían estar relacionadas con el volumen mensual?

---

# Paso 2. Identificar Features y Target

Antes de entrenar, necesitamos definir qué queremos predecir.

### Prompt 2: Selección de variables

> Queremos desarrollar modelos de regresión para estimar OperacionesMensuales.
>
> Analizá las columnas del dataset e identificá:
>
> 1. La variable objetivo numérica.
> 2. Las features que podrían utilizarse.
> 3. Las columnas que deberían excluirse.
> 4. Posibles problemas de Data Leakage.
>
> Considerá que las predicciones deben realizarse antes de comenzar el mes que queremos estimar.
>
> Por lo tanto, solamente podemos utilizar información disponible en ese momento.
>
> Presentá una tabla con las variables, su función y la justificación.
>
> No entrenes modelos todavía.

### Análisis

Verificá:

- ¿Cuál es la variable objetivo?
- ¿Qué features utilizaremos?
- ¿Por qué debemos excluir identificadores?
- ¿Por qué no podemos utilizar el volumen real del mes que queremos predecir?

---

# Paso 3. Preparar los datos

Antes de entrenar, necesitamos preparar la información.

Utilizaremos una separación temporal para evitar que el modelo aprenda utilizando información posterior al período evaluado.

### Prompt 3: Preparación

> Prepará los datos históricos para desarrollar modelos de regresión.
>
> Utilizá OperacionesMensuales como variable objetivo.
>
> Realizá las siguientes tareas:
>
> 1. Seleccioná las features apropiadas.
> 2. Excluí los identificadores que no aporten información predictiva.
> 3. Verificá y tratá los valores faltantes cuando corresponda.
> 4. Prepará las variables para utilizarlas con algoritmos de regresión.
> 5. Separá los datos históricos en entrenamiento y validación respetando el orden temporal.
> 6. Utilizá los períodos más recientes del archivo histórico para validación.
>
> Evitá Data Leakage.
>
> Las transformaciones que aprendan parámetros deben ajustarse solamente con los datos de entrenamiento.
>
> Mostrá la cantidad de registros y los períodos utilizados en cada conjunto.
>
> No entrenes modelos todavía.

### Análisis

- ¿Por qué debemos respetar el orden temporal?
- ¿Qué diferencia existe entre entrenamiento y validación?
- ¿Qué sucedería si utilizáramos información futura?

---

# Paso 4. Entrenar Linear Regression

Comenzaremos con **Linear Regression**, uno de los algoritmos más sencillos de regresión.

### Prompt 4: Regresión lineal

> Utilizando los datos preparados, entrená un modelo Linear Regression.
>
> Utilizá Scikit-learn si está disponible.
>
> Entrená el modelo solamente con el conjunto de entrenamiento.
>
> Evaluá sus resultados sobre el conjunto de validación.
>
> Calculá:
>
> - MAE.
> - RMSE.
> - R².
>
> Explicá qué significa cada métrica.
>
> Mostrá también una tabla con algunos valores reales y sus correspondientes predicciones.
>
> Conservá el modelo y sus resultados para compararlos posteriormente.
>
> No utilices todavía el archivo del período de evaluación.

### Análisis

- ¿Cuál fue el error absoluto promedio?
- ¿Qué representa RMSE?
- ¿Qué significa el valor de R²?
- ¿Las predicciones parecen razonables?

---

# Paso 5. Entrenar Decision Tree Regressor

Ahora utilizaremos un árbol de decisión para regresión.

### Prompt 5: Árbol de regresión

> Utilizando exactamente los mismos conjuntos de entrenamiento y validación, entrená un modelo Decision Tree Regressor.
>
> Utilizá Scikit-learn si está disponible.
>
> Configurá:
>
> - max_depth=5.
> - random_state=42.
>
> No modifiques la separación temporal.
>
> Evaluá el modelo sobre el mismo conjunto de validación.
>
> Calculá:
>
> - MAE.
> - RMSE.
> - R².
>
> Compará brevemente los resultados con Linear Regression.
>
> Conservá el modelo y sus métricas para la comparación final.

### Análisis

- ¿Mejoró el MAE?
- ¿Cambió el RMSE?
- ¿El árbol obtuvo un R² superior?
- ¿Un algoritmo más complejo produjo mejores resultados?

---

# Paso 6. Entrenar Random Forest Regressor

El tercer algoritmo será **Random Forest Regressor**.

Este algoritmo combina múltiples árboles de decisión para producir estimaciones.

### Prompt 6: Random Forest

> Utilizando exactamente los mismos conjuntos de entrenamiento y validación, entrená un modelo Random Forest Regressor.
>
> Utilizá Scikit-learn si está disponible.
>
> Configurá:
>
> - n_estimators=100.
> - max_depth=8.
> - random_state=42.
>
> No modifiques la separación temporal.
>
> Evaluá el modelo sobre el mismo conjunto de validación.
>
> Calculá:
>
> - MAE.
> - RMSE.
> - R².
>
> Compará brevemente sus resultados con Linear Regression y Decision Tree.
>
> Conservá el modelo entrenado y sus métricas.

### Análisis

- ¿Qué algoritmo obtuvo menor MAE?
- ¿Cuál obtuvo menor RMSE?
- ¿Cuál consiguió mayor R²?
- ¿Random Forest superó necesariamente a los otros modelos?

---

# Paso 7. Comparar los modelos

Antes de utilizar los datos del segundo archivo, compararemos los resultados obtenidos durante la validación.

### Prompt 7: Comparación de algoritmos

> Compará los tres modelos entrenados:
>
> 1. Linear Regression.
> 2. Decision Tree Regressor.
> 3. Random Forest Regressor.
>
> Utilizá exclusivamente los resultados de validación.
>
> Construí una tabla con:
>
> - Algoritmo.
> - MAE.
> - RMSE.
> - R².
>
> Identificá qué algoritmo obtuvo:
>
> - Menor MAE.
> - Menor RMSE.
> - Mayor R².
>
> Explicá las diferencias.
>
> Seleccioná el modelo que consideres más apropiado para continuar con la evaluación final y justificá tu elección.
>
> No vuelvas a entrenar los modelos todavía.

### Análisis

La comparación debe permitirnos seleccionar un modelo antes de utilizar los datos del período posterior.

**No debemos elegir un modelo basándonos en resultados que todavía no deberíamos conocer.**

---

# Paso 8. Generar predicciones para un nuevo período

Ahora utilizaremos el segundo archivo.

**Archivo:** `Operaciones_Bancarias_Real.xlsx`

Este archivo contiene las características de períodos posteriores y los resultados reales correspondientes.

Sin embargo, todavía no queremos que Analyst utilice los resultados reales.

### Prompt 8: Predicción

> Ahora vamos a evaluar los modelos sobre períodos posteriores.
>
> Voy a adjuntar un segundo archivo llamado Operaciones_Bancarias_Real.xlsx.
>
> Utilizá exclusivamente las features disponibles antes del comienzo de cada mes.
>
> No utilices la columna OperacionesMensuales del segundo archivo para entrenar, ajustar, seleccionar modelos ni generar predicciones.
>
> Aplicá los tres modelos entrenados anteriormente para generar estimaciones sobre los nuevos registros.
>
> No vuelvas a entrenar ni ajustar los modelos.
>
> Generá una tabla con:
>
> - ID_Registro.
> - Sucursal.
> - Mes.
> - Prediccion_LinearRegression.
> - Prediccion_DecisionTree.
> - Prediccion_RandomForest.
>
> Conservá las predicciones para compararlas posteriormente con los resultados reales.
>
> No calcules todavía las métricas de evaluación final.

### Actividad

1. Adjuntá `Operaciones_Bancarias_Real.xlsx`.
2. Ejecutá el prompt.
3. Revisá las predicciones.
4. Comprobá que no se haya utilizado la variable objetivo como entrada.

**Importante:** si Analyst no puede mantener los modelos entrenados entre pasos, será necesario revisar el procedimiento y ejecutar el código correspondiente en un entorno que permita conservarlos. No debemos sustituir predicciones ejecutadas por estimaciones inventadas.

---

# Paso 9. Comparar predicciones con resultados reales

Ahora sí vamos a revelar los valores reales del segundo archivo.

El objetivo es comprobar qué tan cerca estuvieron las predicciones.

### Prompt 9: Comparación con la realidad

> Utilizando las predicciones generadas anteriormente y los valores reales de OperacionesMensuales del segundo archivo, realizá una comparación.
>
> No vuelvas a entrenar ni modificar los modelos.
>
> Construí una tabla con:
>
> - ID_Registro.
> - Sucursal.
> - Mes.
> - OperacionesMensuales reales.
> - Predicción de Linear Regression.
> - Predicción de Decision Tree.
> - Predicción de Random Forest.
>
> Calculá también el error absoluto de cada modelo para cada registro.
>
> Mostrá los resultados de manera ordenada.
>
> Explicá qué diferencias observás entre los valores reales y las predicciones.

### Análisis

- ¿Qué modelo produjo estimaciones más cercanas?
- ¿Existen registros con errores importantes?
- ¿Los modelos tienden a sobreestimar o subestimar?
- ¿Las diferencias parecen similares entre sucursales?

---

# Paso 10. Evaluar el desempeño final

Ahora calcularemos las métricas utilizando los resultados reales del segundo archivo.

### Prompt 10: Evaluación final

> Evaluá los tres modelos utilizando exclusivamente las predicciones ya generadas y los resultados reales del segundo archivo.
>
> Calculá para cada modelo:
>
> - MAE.
> - RMSE.
> - R².
>
> Construí una tabla comparativa.
>
> Explicá:
>
> 1. Qué modelo obtuvo menor error absoluto promedio.
> 2. Qué modelo presentó menor penalización por errores grandes.
> 3. Qué modelo obtuvo mayor R².
> 4. Si los resultados coinciden con lo observado durante la validación.
> 5. Qué diferencias encontramos entre el desempeño de validación y el desempeño final.
>
> No modifiques los modelos ni sus predicciones.

### Análisis

Este paso permite comprobar si los modelos se comportan adecuadamente sobre nuevos períodos.

Un modelo puede obtener excelentes resultados durante el desarrollo y presentar errores mayores frente a nuevos datos.

Por eso, la evaluación final es fundamental.

---

# Paso 11. Visualizar valores reales versus predichos

Las métricas permiten resumir errores, pero también necesitamos observar visualmente las predicciones.

### Prompt 11: Visualización

> Generá visualizaciones para comparar los valores reales de OperacionesMensuales con las predicciones de los tres modelos.
>
> Creá:
>
> 1. Un gráfico de dispersión de valores reales versus predichos para cada modelo.
> 2. Una línea de referencia que represente predicción perfecta.
> 3. Un gráfico de distribución de errores para cada algoritmo.
>
> Utilizá los resultados del segundo archivo.
>
> Explicá qué patrones observás.
>
> Identificá posibles sobreestimaciones, subestimaciones y errores extremos.

### Análisis

- ¿Qué modelo presenta puntos más cercanos a la línea de predicción perfecta?
- ¿Existen errores sistemáticos?
- ¿Algún modelo presenta errores especialmente grandes?
- ¿Las visualizaciones coinciden con las métricas calculadas?

---

# Paso 12. Interpretar los resultados desde el negocio

Hasta ahora analizamos los resultados desde una perspectiva técnica.

Ahora debemos comprender qué significan para la institución financiera.

### Prompt 12: Interpretación de negocio

> Actuá como un especialista en ciencia de datos que debe presentar los resultados a responsables de operaciones bancarias.
>
> Considerá las métricas y predicciones de los tres modelos.
>
> Explicá:
>
> 1. Qué modelo produjo las estimaciones más confiables según los resultados disponibles.
> 2. Qué consecuencias podría tener subestimar el volumen mensual de operaciones.
> 3. Qué consecuencias podría tener sobreestimar ese volumen.
> 4. Qué nivel de error deberíamos considerar aceptable para planificar recursos.
> 5. Qué información adicional necesitaríamos antes de utilizar el modelo en un proceso real.
>
> Presentá las conclusiones en lenguaje de negocio.
>
> No afirmes que los resultados garantizan el desempeño futuro.

---

# Paso 13. Examinar el código Python

Cuando Analyst permite acceder al código utilizado, podemos examinar cómo se desarrollaron los modelos.

### Prompt 13: Código y reproducibilidad

> Mostrá el código Python utilizado para:
>
> 1. Preparar los datos.
> 2. Separar entrenamiento y validación.
> 3. Entrenar Linear Regression.
> 4. Entrenar Decision Tree Regressor.
> 5. Entrenar Random Forest Regressor.
> 6. Generar predicciones.
> 7. Calcular MAE, RMSE y R².
>
> Identificá las bibliotecas utilizadas y explicá brevemente las principales funciones.
>
> Diferenciá el código efectivamente ejecutado de cualquier código adicional que propongas como ejemplo.
>
> Explicá cómo podríamos conservar y reutilizar este procedimiento en otro entorno Python.

Si el código está disponible, podés guardarlo para estudiarlo y reutilizarlo posteriormente.

---

# Reflexión final

Durante este laboratorio desarrollamos tres modelos de regresión utilizando información histórica.

Posteriormente, aplicamos esos modelos sobre períodos nuevos y comparamos las predicciones con los resultados reales.

Esto permite comprender una diferencia fundamental:

**Un modelo que funciona bien con datos históricos no necesariamente producirá predicciones igualmente precisas sobre datos nuevos.**

También comprobamos que diferentes algoritmos pueden producir resultados distintos.

Un algoritmo más complejo no garantiza mejores estimaciones.

La elección debe considerar:

- El tamaño de los errores.
- La frecuencia de errores grandes.
- La estabilidad de las predicciones.
- La interpretabilidad.
- El costo de los errores.
- Las necesidades del negocio.

---

# Conclusiones

En este laboratorio utilizamos Analyst para desarrollar y comparar tres algoritmos de regresión:

- **Linear Regression.**
- **Decision Tree Regressor.**
- **Random Forest Regressor.**

Entrenamos los modelos utilizando datos históricos.

Evaluamos su desempeño mediante:

- MAE.
- RMSE.
- R².

Posteriormente, generamos predicciones para nuevos períodos y las comparamos con resultados reales.

Este procedimiento permite comprender la importancia de evaluar modelos utilizando información que no participó en el entrenamiento.

La inteligencia artificial puede ayudarnos a preparar datos, generar código, entrenar modelos y analizar resultados.

Pero seguimos siendo responsables de validar los procedimientos e interpretar las conclusiones.

**El objetivo no es encontrar el algoritmo más sofisticado, sino desarrollar modelos que produzcan estimaciones suficientemente confiables para mejorar decisiones reales.**
