# Laboratorio: Evaluación de un Modelo de Machine Learning con Analyst

## Objetivos

En este laboratorio utilizaremos el agente **Analyst de Microsoft 365 Copilot** para evaluar los resultados de un modelo de clasificación.

Al finalizar, podremos:

- Comprender la diferencia entre resultados reales y predicciones.
- Calcular e interpretar Accuracy, Precision, Recall y F1-score.
- Construir e interpretar una matriz de confusión.
- Identificar verdaderos positivos, verdaderos negativos, falsos positivos y falsos negativos.
- Comprender por qué una métrica elevada no garantiza que un modelo sea adecuado.
- Utilizar inteligencia artificial para analizar resultados de Machine Learning.

**Duración estimada:** 15-20 minutos.

---

## Escenario

Una institución financiera desarrolló un modelo de Machine Learning para identificar préstamos con riesgo de incumplimiento.

El modelo ya fue entrenado y evaluado utilizando un conjunto de datos de prueba.

Nuestro trabajo no consiste en entrenar un nuevo modelo, sino en **evaluar qué tan bien funcionó el modelo existente**.

Disponemos de un archivo Excel que contiene los resultados de 1.000 préstamos.

Para cada préstamo conocemos:

- El resultado real observado.
- La predicción realizada por el modelo.

A partir de esta información calcularemos diferentes métricas para comprender el desempeño del modelo.

---

## Dataset

**Archivo:** `Resultados_Modelo_Crediticio.xlsx`

El archivo contiene las siguientes columnas:

| Columna | Descripción |
|---|---|
| `ID_Prestamo` | Identificador del préstamo. |
| `ResultadoReal` | Resultado observado: 0 = Sin incumplimiento, 1 = Incumplimiento. |
| `ResultadoPredicho` | Clasificación realizada por el modelo: 0 = Sin incumplimiento, 1 = Incumplimiento. |

El valor **1 representa la clase positiva**, es decir, incumplimiento crediticio.

Los registros corresponden a datos sintéticos preparados para esta actividad.

---

# Paso 1. Cargar los resultados en Analyst

1. Abrí Microsoft 365 Copilot.
2. Seleccioná el agente **Analyst**.
3. Adjuntá el archivo `Resultados_Modelo_Crediticio.xlsx`.
4. Iniciá una conversación utilizando el siguiente prompt.

### Prompt 1: Comprender los datos

> Analizá el archivo Excel adjunto.
>
> Contiene los resultados de un modelo de clasificación utilizado para identificar posibles incumplimientos crediticios.
>
> Las columnas son:
>
> - ID_Prestamo: identificador del préstamo.
> - ResultadoReal: resultado observado.
> - ResultadoPredicho: clasificación generada por el modelo.
>
> El valor 1 representa incumplimiento y el valor 0 representa ausencia de incumplimiento.
>
> Explicá qué representa cada columna, verificá la cantidad de registros y mostrá cuántos préstamos registraron incumplimiento real y cuántos no.
>
> No calcules todavía métricas de evaluación.

### Resultado esperado

Analyst debería identificar:

- La cantidad total de préstamos.
- La cantidad de casos reales de incumplimiento.
- La cantidad de casos sin incumplimiento.
- El significado de las columnas.

---

# Paso 2. Calcular Accuracy

La primera métrica que analizaremos es **Accuracy**, también denominada exactitud.

Accuracy representa la proporción total de predicciones correctas realizadas por el modelo.

### Prompt 2: Accuracy

> Utilizando las columnas ResultadoReal y ResultadoPredicho, calculá exclusivamente el Accuracy del modelo.
>
> Mostrá:
>
> 1. La fórmula utilizada.
> 2. La cantidad de predicciones correctas.
> 3. La cantidad total de registros.
> 4. El resultado expresado como porcentaje.
>
> Explicá qué mide Accuracy y qué conclusión inicial podemos obtener sobre el desempeño del modelo.
>
> No calcules otras métricas todavía.

### Análisis

Considerá las siguientes preguntas:

- ¿Qué porcentaje de predicciones fue correcto?
- ¿Podemos afirmar que el modelo es bueno solamente por su Accuracy?
- ¿Qué sucedería si la mayoría de los préstamos no presentara incumplimiento?

**Importante:** una exactitud elevada puede resultar engañosa cuando las clases están desbalanceadas.

---

# Paso 3. Calcular Precision

La segunda métrica es **Precision**.

Precision permite evaluar qué proporción de las predicciones positivas fue correcta.

En nuestro escenario, una predicción positiva significa que el modelo identificó un posible incumplimiento.

### Prompt 3: Precision

> Calculá exclusivamente el Precision del modelo utilizando ResultadoReal y ResultadoPredicho.
>
> Considerá incumplimiento (1) como la clase positiva.
>
> Mostrá:
>
> 1. La fórmula utilizada.
> 2. La cantidad de verdaderos positivos (TP).
> 3. La cantidad de falsos positivos (FP).
> 4. El resultado expresado como porcentaje.
>
> Explicá qué mide Precision y cómo debemos interpretar el resultado en el contexto del riesgo crediticio.
>
> No calcules otras métricas.

### Análisis

Reflexioná sobre estas preguntas:

- Cuando el modelo predice incumplimiento, ¿con qué frecuencia acierta?
- ¿Qué representa un falso positivo?
- ¿Qué consecuencias podría tener clasificar incorrectamente un préstamo como riesgoso?

Un falso positivo puede provocar revisiones innecesarias o intervenciones injustificadas.

Por eso, Precision puede resultar relevante cuando las predicciones positivas generan acciones costosas.

---

# Paso 4. Calcular Recall

La tercera métrica es **Recall**, también denominada sensibilidad.

Recall mide qué proporción de los casos realmente positivos fue identificada correctamente.

En nuestro escenario, representa la capacidad del modelo para identificar préstamos que efectivamente registraron incumplimiento.

### Prompt 4: Recall

> Calculá exclusivamente el Recall del modelo utilizando ResultadoReal y ResultadoPredicho.
>
> Considerá incumplimiento (1) como la clase positiva.
>
> Mostrá:
>
> 1. La fórmula utilizada.
> 2. La cantidad de verdaderos positivos (TP).
> 3. La cantidad de falsos negativos (FN).
> 4. El resultado expresado como porcentaje.
>
> Explicá qué mide Recall.
>
> Analizá qué consecuencias puede tener un Recall bajo cuando intentamos identificar posibles incumplimientos crediticios.
>
> No calcules otras métricas.

### Análisis

Considerá las siguientes preguntas:

- ¿Qué proporción de los incumplimientos reales logró identificar el modelo?
- ¿Cuántos incumplimientos no fueron detectados?
- ¿Qué representa un falso negativo?
- ¿Por qué un modelo con Accuracy elevado podría tener un Recall bajo?

En determinados escenarios, los falsos negativos pueden resultar especialmente costosos.

Sin embargo, aumentar Recall también puede incrementar la cantidad de falsos positivos.

---

# Paso 5. Calcular F1-score

La cuarta métrica es **F1-score**.

F1-score combina Precision y Recall mediante su media armónica.

Resulta útil cuando necesitamos considerar conjuntamente ambas métricas.

### Prompt 5: F1-score

> Calculá exclusivamente el F1-score del modelo.
>
> Considerá incumplimiento (1) como la clase positiva.
>
> Mostrá:
>
> 1. La fórmula utilizada.
> 2. El valor de Precision.
> 3. El valor de Recall.
> 4. El resultado de F1-score expresado como porcentaje.
>
> Explicá qué representa esta métrica y por qué puede resultar útil cuando las clases están desbalanceadas.
>
> Interpretá el resultado obtenido.

### Análisis

- ¿Qué sucede con F1-score cuando Precision o Recall son bajos?
- ¿Por qué F1-score puede ofrecer una perspectiva diferente de Accuracy?
- ¿F1-score considera directamente los costos económicos de los errores?

Recordá que F1-score no reemplaza el análisis del problema de negocio.

---

# Paso 6. Construir la matriz de confusión

La **matriz de confusión (Confusion Matrix)** permite visualizar cómo se distribuyen las predicciones correctas e incorrectas.

En clasificación binaria encontramos cuatro resultados posibles:

| Resultado | Significado |
|---|---|
| True Positive (TP) | El modelo predijo incumplimiento y efectivamente ocurrió. |
| True Negative (TN) | El modelo predijo ausencia de incumplimiento y no ocurrió. |
| False Positive (FP) | El modelo predijo incumplimiento, pero no ocurrió. |
| False Negative (FN) | El modelo predijo ausencia de incumplimiento, pero ocurrió. |

### Prompt 6: Matriz de confusión

> Construí la matriz de confusión del modelo utilizando ResultadoReal y ResultadoPredicho.
>
> Considerá incumplimiento (1) como la clase positiva.
>
> Identificá y calculá:
>
> - True Positives (TP).
> - True Negatives (TN).
> - False Positives (FP).
> - False Negatives (FN).
>
> Presentá los resultados en una matriz de confusión de 2 × 2.
>
> Utilizá las filas para los resultados reales y las columnas para los resultados predichos.
>
> Incluí las etiquetas 0 y 1 y mostrá la cantidad de casos en cada celda.
>
> Generá también un heatmap de la matriz de confusión.
>
> Explicá qué representa cada celda en el contexto del riesgo crediticio.
>
> Verificá que la suma de TP, TN, FP y FN coincida con la cantidad total de registros.

### Análisis

Observá la matriz y respondé:

1. ¿Cuántos préstamos fueron clasificados correctamente?
2. ¿Cuántos incumplimientos reales no fueron identificados?
3. ¿Cuántos préstamos fueron clasificados incorrectamente como posibles incumplimientos?
4. ¿Qué tipo de error podría tener mayores consecuencias para el banco?

---

# Paso 7. Evaluación integral del modelo

Hasta ahora analizamos las métricas individualmente.

Ahora debemos interpretarlas en conjunto.

### Prompt 7: Evaluación del modelo

> Considerando las métricas que calculamos anteriormente:
>
> - Accuracy.
> - Precision.
> - Recall.
> - F1-score.
> - Matriz de confusión.
>
> Elaborá una tabla comparativa con los resultados.
>
> Después respondé:
>
> 1. ¿Qué tan bueno parece el modelo si solamente observamos Accuracy?
> 2. ¿Qué cambia cuando analizamos Precision y Recall?
> 3. ¿Qué información aporta F1-score?
> 4. ¿Cuáles son los principales errores que comete el modelo?
> 5. ¿Podemos concluir que este modelo es adecuado para utilizarse en una institución financiera?
> 6. ¿Qué información adicional necesitaríamos para determinar su utilidad real?
>
> Fundamentá las conclusiones utilizando los resultados calculados.
>
> No entrenes nuevos modelos ni modifiques las predicciones existentes.

---

# Paso 8. Reflexión final

Consideremos la siguiente situación:

Un equipo de ciencia de datos presenta un modelo de riesgo crediticio con un Accuracy muy elevado.

La presentación destaca que el modelo clasifica correctamente la gran mayoría de los préstamos.

Sin embargo, cuando analizamos otras métricas descubrimos que una proporción importante de los incumplimientos reales no fue identificada.

Esto nos lleva a una pregunta fundamental:

**¿Podemos considerar exitoso un modelo solamente porque tiene una exactitud elevada?**

La respuesta depende del objetivo, de la distribución de las clases y de las consecuencias de los errores.

Un modelo puede tener excelentes métricas globales y, sin embargo, resultar inadecuado para el problema que queremos resolver.

En una institución financiera debemos considerar:

- El costo de los falsos positivos.
- El costo de los falsos negativos.
- La frecuencia real de incumplimientos.
- Las acciones que se tomarán a partir de las predicciones.
- Las restricciones operativas y regulatorias.
- El impacto de las decisiones sobre los clientes.

---

# Conclusiones

En este laboratorio utilizamos Analyst para evaluar un modelo de clasificación sin necesidad de entrenarlo.

Calculamos cuatro métricas fundamentales:

- **Accuracy:** proporción total de predicciones correctas.
- **Precision:** proporción de predicciones positivas que fueron correctas.
- **Recall:** proporción de casos positivos reales identificados correctamente.
- **F1-score:** medida que combina Precision y Recall.

También construimos una matriz de confusión para comprender los diferentes tipos de resultados.

El análisis demuestra que ninguna métrica debería interpretarse de manera aislada.

**Un modelo técnicamente preciso no necesariamente es un modelo útil para el negocio.**

La inteligencia artificial puede ayudarnos a calcular e interpretar métricas, pero la evaluación final requiere comprender el problema, las consecuencias de los errores y las decisiones que se tomarán.

**El objetivo de Machine Learning no es obtener la métrica más alta, sino desarrollar modelos confiables que contribuyan a resolver problemas reales.**
