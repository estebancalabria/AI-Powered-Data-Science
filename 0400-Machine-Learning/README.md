# Machine Learning

## Objetivos de aprendizaje

- Explicar qué es Machine Learning y distinguirlo de EDA.
- Diferenciar aprendizaje supervisado y no supervisado.
- Identificar features y variable objetivo en un problema.
- Describir entrenamiento, prueba, evaluación, sobreajuste y pipeline.

## Conceptos principales

Machine Learning (aprendizaje automático) reúne métodos que ajustan modelos a datos para encontrar patrones útiles en una tarea definida. En el aprendizaje supervisado se dispone de una variable objetivo conocida para los ejemplos de entrenamiento; en el no supervisado se buscan estructuras sin una etiqueta objetivo explícita. EDA ayuda a comprender los datos; un modelo, en cambio, debe entrenarse y evaluarse según un objetivo.

## Desarrollo de contenidos

- **Problemas habituales:** clasificación para predecir categorías, regresión para estimar valores numéricos y detección de anomalías para señalar observaciones inusuales según un criterio.
- **Features y objetivo:** las features son variables utilizadas como entradas del modelo. La variable objetivo representa lo que se desea predecir en tareas supervisadas. Su definición debe evitar ambigüedad y fuga de información.
- **Proceso:** definir tarea y métrica, comprender y preparar datos, separar datos para entrenamiento y prueba, entrenar, evaluar e interpretar. La separación permite estimar el desempeño en datos no utilizados para ajustar el modelo.
- **Sobreajuste:** ocurre cuando el modelo se adapta demasiado a particularidades del conjunto de entrenamiento y generaliza mal. Un resultado alto en entrenamiento no basta para demostrar capacidad predictiva.
- **Preparación y calidad:** la limpieza forma parte del proceso porque errores, faltantes o transformaciones incoherentes pueden distorsionar el aprendizaje. El diagnóstico general se introduce aquí; su tratamiento detallado corresponde al módulo 0800.
- **Pipeline de datos y de ML:** un pipeline organiza operaciones reproducibles en una secuencia. En ML puede abarcar preparación de features, ajuste y predicción; debe evitar que información del conjunto de prueba influya indebidamente en el entrenamiento.
- **scikit-learn:** se introduce como referencia de conceptos y herramientas comunes para construir flujos de ML en Python, sin asumir que esté disponible dentro del Agente Analista.

## Aplicación de IA

La IA puede ayudar a precisar el objetivo, identificar posibles features, proponer un flujo y explicar métricas o código. Sus propuestas deben contrastarse con el diseño de evaluación, el contexto temporal y las reglas de negocio. La selección final y la comprobación de fuga, sesgo y generalización requieren criterio profesional.

## Laboratorios

Las prácticas se incorporarán posteriormente. Esta sección no describe ejercicios ni resultados de ejecución.

## Conceptos clave

**Aprendizaje supervisado**, **no supervisado**, **features**, **variable objetivo**, **entrenamiento**, **prueba**, **sobreajuste** y **pipeline**.
