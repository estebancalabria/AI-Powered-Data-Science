# Laboratorio: Predicción de Riesgo Crediticio con Machine Learning

## Objetivos

En este laboratorio utilizaremos el agente **Analyst de Microsoft 365 Copilot** para desarrollar y comparar diferentes modelos de clasificación.

Al finalizar, podremos:

- Identificar features y variable objetivo.
- Preparar datos para Machine Learning.
- Separar datos de entrenamiento y prueba.
- Entrenar diferentes algoritmos de clasificación.
- Evaluar modelos utilizando Accuracy, Precision, Recall y F1-score.
- Interpretar matrices de confusión.
- Comparar algoritmos y seleccionar un modelo según el problema de negocio.
- Examinar el código Python generado por el agente, cuando esté disponible.

**Duración estimada:** 30-40 minutos.

---

## Escenario

Una institución financiera quiere mejorar su capacidad para identificar préstamos con riesgo de incumplimiento.

Actualmente, el banco dispone de información histórica sobre préstamos otorgados y conoce cuáles registraron incumplimientos durante los 12 meses posteriores a su otorgamiento.

El equipo de ciencia de datos quiere investigar si es posible construir un modelo que estime el riesgo de incumplimiento utilizando información disponible al momento de otorgar el préstamo.

Nuestro objetivo será desarrollar y comparar diferentes modelos de clasificación.

**No buscamos automatizar decisiones crediticias.** Los modelos se utilizarán exclusivamente para analizar y comprender técnicas de Machine Learning.

---

## Dataset

**Archivo:** `Riesgo_Crediticio.xlsx`

El archivo contiene 1.000 registros sintéticos de préstamos.

| Variable | Descripción |
|---|---|
| `ID_Prestamo` | Identificador del préstamo. |
| `Edad` | Edad del solicitante. |
| `IngresoMensual` | Ingreso mensual declarado. |
| `MontoPrestamo` | Importe del préstamo otorgado. |
| `CuotaMensual` | Cuota mensual del préstamo. |
| `AntiguedadLaboral` | Años de antigüedad laboral. |
| `HistorialAtrasos` | Cantidad de atrasos anteriores al otorgamiento. |
| `PorcentajeEndeudamiento` | Porcentaje del ingreso comprometido en obligaciones financieras. |
| `Incumplimiento` | Variable objetivo: 0 = No, 1 = Sí. |

La variable `Incumplimiento` indica si el préstamo registró incumplimiento durante los 12 meses posteriores al otorgamiento.

Los datos son ficticios y fueron preparados exclusivamente para esta actividad.

---

# Paso 1. Cargar y explorar el dataset

1. Abrí Microsoft 365 Copilot.
2. Seleccioná el agente **Analyst**.
3. Adjuntá el archivo `Riesgo_Crediticio.xlsx`.
4. Utilizá el siguiente prompt.

### Prompt 1: Exploración inicial

> Analizá el archivo Excel adjunto.
>
> Contiene información histórica de préstamos bancarios y una variable llamada Incumplimiento.
>
> El valor 1 representa un préstamo que registró incumplimiento durante los 12 meses posteriores a su otorgamiento.
>
> El valor 0 representa un préstamo que no registró incumplimiento durante ese período.
>
> Realizá una exploración inicial:
>
> 1. Identificá las variables disponibles.
> 2. Mostrá la cantidad de registros.
> 3. Identificá los tipos de datos.
> 4. Detectá valores faltantes.
> 5. Calculá cuántos préstamos registraron incumplimiento y cuántos no.
> 6. Mostrá la distribución porcentual de ambas clases.
>
> No entrenes ningún modelo todavía.

### Análisis

Observá los resultados.

- ¿Cuántos registros tenemos?
- ¿Qué porcentaje corresponde a incumplimientos?
- ¿Las clases están balanceadas?
- ¿Existen problemas de calidad de datos?

---

# Paso 2. Identificar Features y Label

Antes de entrenar, necesitamos definir qué información utilizará el modelo.

### Prompt 2: Selección de variables

> Queremos desarrollar un modelo de clasificación binaria para estimar el incumplimiento crediticio.
>
> Analizá las columnas del dataset e identificá:
>
> 1. La variable objetivo (label).
> 2. Las variables que podrían utilizarse como features.
> 3. Las variables que deberían excluirse.
> 4. Posibles problemas de Data Leakage.
>
> Presentá una tabla con las variables y sus funciones.
>
> Considerá que solamente podemos utilizar información disponible al momento de otorgar el préstamo.
>
> No entrenes el modelo todavía.

### Análisis

Verificá que:

- `Incumplimiento` sea la variable objetivo.
- `ID_Prestamo` no se utilice como feature.
- Las variables seleccionadas estén disponibles al momento de realizar la predicción.

---

# Paso 3. Preparar los datos

Antes del entrenamiento, necesitamos preparar la información.

Esto puede incluir:

- Tratamiento de valores faltantes.
- Conversión de tipos de datos.
- Selección de variables.
- Escalado de características.
- Separación de entrenamiento y prueba.

### Prompt 3: Preparación

> Prepará el dataset para desarrollar modelos de clasificación binaria.
>
> Utilizá Incumplimiento como variable objetivo.
>
> Excluí ID_Prestamo de las features.
>
> Realizá las siguientes tareas:
>
> 1. Verificá los tipos de datos.
> 2. Identificá valores faltantes y tratálos si corresponde.
> 3. Separá las features de la variable objetivo.
> 4. Dividí los registros en 80 % para entrenamiento y 20 % para prueba.
> 5. Utilizá una separación estratificada para conservar aproximadamente la proporción de incumplimientos.
> 6. Utilizá random_state=42 para permitir reproducibilidad.
>
> Evitá Data Leakage.
>
> Las transformaciones que aprendan parámetros de los datos deben ajustarse exclusivamente sobre entrenamiento.
>
> Mostrá cuántos registros quedaron en cada conjunto y la distribución de clases.
>
> No entrenes ningún modelo todavía.

### Análisis

- ¿Cuántos registros quedaron para entrenamiento?
- ¿Cuántos para prueba?
- ¿Por qué necesitamos separar los datos?
- ¿Qué sucedería si entrenáramos y evaluáramos utilizando los mismos registros?

**Importante:** utilizaremos la misma separación para comparar todos los algoritmos.

---

# Paso 4. Entrenar un modelo de Regresión Logística

Comenzaremos con **Logistic Regression**, un algoritmo habitual de clasificación binaria.

Aunque contiene la palabra regresión, se utiliza para estimar probabilidades de pertenencia a una clase.

### Prompt 4: Regresión logística

> Utilizando los conjuntos de entrenamiento y prueba preparados anteriormente, entrená un modelo de clasificación mediante Logistic Regression.
>
> Utilizá Scikit-learn si está disponible en el entorno.
>
> Aplicá el escalado necesario mediante un pipeline, ajustándolo solamente con los datos de entrenamiento.
>
> Utilizá random_state=42 cuando corresponda.
>
> Evaluá el modelo exclusivamente sobre el conjunto de prueba.
>
> Calculá:
>
> - Accuracy.
> - Precision.
> - Recall.
> - F1-score.
> - Matriz de confusión.
>
> Considerá Incumplimiento=1 como clase positiva.
>
> Utilizá un umbral de clasificación de 0,5.
>
> Mostrá los resultados y explicá brevemente qué indican.
>
> Conservá este modelo y sus métricas para compararlo posteriormente con otros algoritmos.

### Análisis

- ¿Qué Accuracy obtuvo?
- ¿Qué proporción de incumplimientos identificó?
- ¿Cuántos falsos positivos y falsos negativos produjo?

---

# Paso 5. Entrenar un Árbol de Decisión

Ahora utilizaremos **Decision Tree**, un algoritmo que construye reglas de decisión a partir de las características de los datos.

### Prompt 5: Árbol de decisión

> Utilizando exactamente los mismos conjuntos de entrenamiento y prueba, entrená un modelo Decision Tree Classifier.
>
> Utilizá Scikit-learn si está disponible.
>
> Configurá:
>
> - random_state=42.
> - max_depth=5.
>
> No modifiques la separación de datos.
>
> Evaluá el modelo sobre el mismo conjunto de prueba utilizado anteriormente.
>
> Calculá:
>
> - Accuracy.
> - Precision.
> - Recall.
> - F1-score.
> - Matriz de confusión.
>
> Considerá Incumplimiento=1 como clase positiva.
>
> Compará brevemente sus resultados con Logistic Regression.
>
> Conservá el modelo y sus métricas para la comparación final.

### Análisis

- ¿Mejoró alguna métrica?
- ¿Empeoró otra?
- ¿El árbol presenta más falsos positivos o falsos negativos?
- ¿Por qué limitar la profundidad podría ayudar a controlar el sobreajuste?

---

# Paso 6. Entrenar un Random Forest

El tercer algoritmo será **Random Forest**.

Random Forest combina múltiples árboles de decisión para producir un modelo conjunto.

### Prompt 6: Random Forest

> Utilizando exactamente los mismos conjuntos de entrenamiento y prueba, entrená un modelo Random Forest Classifier.
>
> Utilizá Scikit-learn si está disponible.
>
> Configurá:
>
> - n_estimators=100.
> - max_depth=5.
> - random_state=42.
>
> No modifiques la separación de datos.
>
> Evaluá el modelo sobre el mismo conjunto de prueba utilizado anteriormente.
>
> Calculá:
>
> - Accuracy.
> - Precision.
> - Recall.
> - F1-score.
> - Matriz de confusión.
>
> Considerá Incumplimiento=1 como clase positiva.
>
> Compará brevemente los resultados con Logistic Regression y Decision Tree.
>
> Conservá las métricas para la comparación final.

### Análisis

- ¿Random Forest obtuvo mejores resultados?
- ¿Qué métricas mejoraron?
- ¿Qué métricas empeoraron?
- ¿El algoritmo más complejo produjo necesariamente el mejor modelo?

---

# Paso 7. Comparar los tres modelos

Ahora vamos a comparar los resultados de los algoritmos.

### Prompt 7: Comparación de modelos

> Compará los tres modelos que entrenamos:
>
> 1. Logistic Regression.
> 2. Decision Tree.
> 3. Random Forest.
>
> Utilizá exclusivamente los resultados calculados sobre el mismo conjunto de prueba.
>
> Construí una tabla comparativa con:
>
> - Algoritmo.
> - Accuracy.
> - Precision.
> - Recall.
> - F1-score.
> - Verdaderos positivos.
> - Verdaderos negativos.
> - Falsos positivos.
> - Falsos negativos.
>
> Identificá qué modelo obtuvo el mejor resultado en cada métrica.
>
> Explicá si existe un modelo claramente superior o si encontramos diferencias que requieren considerar el objetivo del negocio.
>
> No vuelvas a entrenar los modelos.

### Análisis

Compará los resultados.

- ¿Qué algoritmo obtuvo mayor Accuracy?
- ¿Cuál identificó más incumplimientos?
- ¿Cuál produjo menos falsos positivos?
- ¿Cuál obtuvo mejor F1-score?
- ¿Todos los algoritmos presentan el mismo comportamiento?

---

# Paso 8. Interpretar los resultados desde el negocio

Hasta ahora analizamos métricas técnicas.

Pero necesitamos comprender qué significan para la institución financiera.

### Prompt 8: Interpretación de negocio

> Actuá como un especialista en ciencia de datos que debe presentar los resultados a responsables de riesgo crediticio.
>
> Considerá los tres modelos entrenados y sus métricas.
>
> Explicá:
>
> 1. Qué modelo identificaría una mayor proporción de incumplimientos.
> 2. Qué modelo produciría menos alertas incorrectas.
> 3. Qué consecuencias podrían tener los falsos positivos.
> 4. Qué consecuencias podrían tener los falsos negativos.
> 5. Qué información adicional necesitaríamos antes de seleccionar un modelo para un proceso real.
>
> Proponé qué modelo sería más interesante para continuar investigando y justificá tu elección.
>
> No propongas utilizar automáticamente las predicciones para aprobar o rechazar préstamos.

### Reflexión

Un modelo puede obtener mejores métricas que otro y, sin embargo, no ser el más apropiado para determinada decisión.

La selección depende de:

- El objetivo del negocio.
- Las consecuencias de los errores.
- La distribución de las clases.
- La calidad de los datos.
- La interpretabilidad.
- Las restricciones operativas.

**El mejor modelo no es necesariamente el que obtiene el Accuracy más alto.**

---

# Paso 9. Examinar el código Python generado

Cuando Analyst permite acceder al código utilizado, podemos examinar cómo se realizaron los análisis.

### Prompt 9: Código y reproducibilidad

> Mostrá el código Python utilizado para preparar los datos, entrenar y evaluar los tres modelos.
>
> Identificá:
>
> 1. Las bibliotecas utilizadas.
> 2. La separación de entrenamiento y prueba.
> 3. Las transformaciones aplicadas.
> 4. Los algoritmos utilizados.
> 5. Las funciones de entrenamiento.
> 6. Las funciones utilizadas para calcular métricas.
>
> Explicá brevemente cómo podría reutilizarse este código en un entorno Python.
>
> Diferenciá el código efectivamente ejecutado de cualquier código adicional que propongas como ejemplo.

Si el código está disponible, podés conservarlo para estudiarlo y reutilizarlo posteriormente.

El código generado debe revisarse y probarse antes de utilizarlo en otros entornos.

---

# Conclusiones

En este laboratorio desarrollamos y comparamos tres algoritmos de clasificación:

- **Logistic Regression.**
- **Decision Tree.**
- **Random Forest.**

Utilizamos el mismo conjunto de datos y la misma separación de entrenamiento y prueba para comparar sus resultados.

Evaluamos los modelos mediante:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- Matrices de confusión.

También analizamos las consecuencias de los falsos positivos y falsos negativos.

El laboratorio demuestra que diferentes algoritmos pueden producir resultados distintos sobre un mismo problema.

Sin embargo, una mayor complejidad no garantiza un mejor desempeño.

**La selección de un modelo debe considerar tanto las métricas técnicas como el objetivo del negocio.**

La inteligencia artificial puede ayudarnos a preparar datos, generar código, entrenar modelos y evaluar resultados cuando dispone de las herramientas necesarias.

Pero seguimos siendo responsables de comprender el problema, validar los procedimientos e interpretar las conclusiones.

**El objetivo no es encontrar el algoritmo más sofisticado, sino desarrollar un modelo que permita comprender mejor el problema y contribuya a tomar decisiones fundamentadas.**
