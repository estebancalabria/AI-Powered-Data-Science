# Introducción a Ciencia de Datos

## Objetivos de aprendizaje

Al finalizar este módulo, los participantes podrán:

- Comprender qué es la ciencia de datos y cómo contribuye a resolver problemas de negocio.
- Identificar las principales etapas del proceso de ciencia de datos.
- Diferenciar el análisis exploratorio de datos (EDA) del Machine Learning.
- Reconocer los principales tipos de problemas que pueden abordarse mediante técnicas analíticas.
- Comprender la importancia del conocimiento del negocio para desarrollar soluciones útiles.
- Identificar las razones por las que algunos proyectos de Machine Learning no llegan a generar valor.
- Reconocer cómo la inteligencia artificial generativa está transformando la práctica de la ciencia de datos.

---

## 1. ¿Qué es la ciencia de datos?

La **ciencia de datos (Data Science)** es una disciplina interdisciplinaria que combina estadística, matemáticas, programación, conocimiento del negocio y técnicas de análisis para extraer información útil a partir de los datos.

Su objetivo no consiste simplemente en procesar grandes volúmenes de información o construir modelos matemáticos.

El verdadero propósito es **transformar datos en conocimiento que permita comprender problemas, anticipar comportamientos y mejorar decisiones**.

Para lograrlo, la ciencia de datos combina diferentes capacidades:

- **Estadística y matemáticas:** permiten describir fenómenos, identificar relaciones, cuantificar incertidumbre y evaluar resultados.
- **Programación y computación:** facilitan el procesamiento, transformación y análisis de grandes conjuntos de datos.
- **Conocimiento del dominio:** permite comprender el significado de los datos y relacionarlos con problemas reales.
- **Comunicación:** permite transformar resultados técnicos en información comprensible para quienes deben tomar decisiones.
- **Pensamiento crítico:** permite cuestionar hipótesis, identificar limitaciones y evaluar la confiabilidad de las conclusiones.

### Ejemplo en una institución financiera

Una institución financiera puede utilizar ciencia de datos para:

- Identificar patrones en las transacciones.
- Analizar el comportamiento de sus clientes.
- Estimar la probabilidad de incumplimiento de obligaciones crediticias.
- Detectar operaciones estadísticamente inusuales.
- Anticipar necesidades de liquidez.
- Comprender las razones asociadas con el abandono de clientes.
- Optimizar procesos operativos.

En todos estos casos, los datos constituyen el punto de partida.

Sin embargo, el valor aparece cuando el análisis permite comprender mejor una situación o fundamentar una decisión.

> **Concepto clave:** La ciencia de datos no consiste en construir modelos. Consiste en resolver problemas utilizando evidencia obtenida de los datos.

---

## 2. El proceso de ciencia de datos

Un proyecto de ciencia de datos generalmente atraviesa diferentes etapas.

Aunque existen distintas metodologías, como CRISP-DM, la mayoría comparte una estructura conceptual semejante.

### 2.1. Comprensión del problema de negocio

Antes de comenzar cualquier análisis, debemos comprender qué problema queremos resolver.

Esto implica identificar:

- Qué situación queremos comprender o mejorar.
- Qué decisiones dependen de los resultados.
- Quiénes utilizarán la información.
- Qué restricciones existen.
- Cómo evaluaremos si el proyecto fue exitoso.

**Ejemplo:**

Una institución financiera observa que algunos clientes dejan de utilizar sus productos.

Antes de desarrollar un modelo predictivo, debemos preguntarnos:

- ¿Qué significa exactamente que un cliente abandone la institución?
- ¿Queremos comprender las causas del abandono o anticipar qué clientes podrían abandonar?
- ¿Con cuánto tiempo de anticipación necesitamos una predicción?
- ¿Qué acciones podríamos realizar con esa información?

Estas preguntas determinan el enfoque del proyecto.

### 2.2. Obtención y comprensión de los datos

Una vez definido el problema, debemos identificar qué información necesitamos.

Los datos pueden provenir de:

- Bases de datos transaccionales.
- Sistemas empresariales.
- Archivos Excel o CSV.
- Aplicaciones y servicios.
- APIs.
- Fuentes externas autorizadas.

Pero disponer de datos no significa necesariamente comprenderlos.

Debemos investigar:

- Qué representa cada variable.
- Cómo se generaron los registros.
- Qué período cubren.
- Qué población está representada.
- Qué datos faltan.
- Qué restricciones existen sobre su utilización.

Un conjunto de datos puede ser técnicamente correcto y, aun así, resultar inadecuado para responder una pregunta.

### 2.3. Preparación de los datos

Los datos reales suelen contener problemas que deben resolverse antes del análisis.

Algunas tareas habituales incluyen:

- Identificar valores faltantes.
- Detectar registros duplicados.
- Corregir inconsistencias.
- Normalizar formatos.
- Transformar variables.
- Integrar información de diferentes fuentes.
- Identificar valores atípicos.

La preparación es fundamental porque los errores presentes en los datos pueden propagarse a los análisis y modelos.

Sin embargo, no toda observación inusual debe eliminarse.

En determinados problemas, como la detección de anomalías, esos registros pueden representar precisamente los casos que queremos investigar.

### 2.4. Análisis exploratorio de datos

El **Exploratory Data Analysis (EDA)** permite comprender las características principales de un conjunto de datos.

Durante esta etapa podemos:

- Calcular estadísticas descriptivas.
- Analizar distribuciones.
- Identificar valores extremos.
- Examinar relaciones entre variables.
- Detectar patrones.
- Generar visualizaciones.
- Formular nuevas hipótesis.

El objetivo inmediato del EDA no es necesariamente realizar predicciones.

Es comprender qué información tenemos y qué podemos aprender de ella.

### 2.5. Modelado

Cuando el problema requiere predicción, clasificación u otras tareas de aprendizaje, podemos utilizar técnicas de Machine Learning.

Durante esta etapa se seleccionan algoritmos y se entrenan modelos utilizando datos.

El modelo intenta aprender patrones que puedan generalizarse a observaciones que no utilizó durante el entrenamiento.

Sin embargo, no todos los problemas necesitan Machine Learning.

En algunos casos, un análisis descriptivo o una regla de negocio sencilla puede ser suficiente.

### 2.6. Evaluación

Una vez realizado el análisis o entrenado el modelo, debemos evaluar sus resultados.

La evaluación depende del problema.

Por ejemplo:

- En clasificación podemos utilizar precisión, recall, F1-score y otras métricas.
- En regresión podemos utilizar MAE, RMSE o R².
- En análisis exploratorio podemos verificar la consistencia de los cálculos y la solidez de las interpretaciones.
- En problemas de negocio debemos evaluar si los resultados permiten mejorar decisiones concretas.

Un modelo con buenas métricas estadísticas no necesariamente produce valor empresarial.

### 2.7. Comunicación, implementación y seguimiento

Los resultados deben comunicarse de manera comprensible para quienes los utilizarán.

Esto puede incluir:

- Informes.
- Visualizaciones.
- Dashboards.
- Recomendaciones.
- Modelos integrados en aplicaciones.
- Procesos automatizados de decisión, sujetos a los controles correspondientes.

Cuando una solución se implementa, también es necesario supervisar su comportamiento.

Los datos pueden cambiar, los patrones pueden evolucionar y el rendimiento de los modelos puede deteriorarse.

Por eso, el proceso de ciencia de datos no es estrictamente lineal.

**Es un proceso iterativo:** los resultados de una etapa pueden obligarnos a revisar decisiones anteriores.

---

## 3. Análisis exploratorio de datos (EDA)

El análisis exploratorio constituye una de las actividades fundamentales de la ciencia de datos.

Su propósito es **comprender los datos antes de intentar explicar fenómenos complejos o construir modelos predictivos**.

### Estadísticas descriptivas

Entre las medidas más utilizadas encontramos:

- **Media:** promedio aritmético de los valores.
- **Mediana:** valor central de una distribución ordenada.
- **Moda:** valor que aparece con mayor frecuencia.
- **Varianza:** medida de dispersión respecto de la media.
- **Desviación estándar:** medida de dispersión expresada en las unidades originales.
- **Percentiles:** valores que permiten comprender la posición relativa de las observaciones.

### Visualización de datos

Las visualizaciones ayudan a identificar patrones que pueden resultar difíciles de reconocer mediante tablas.

Algunos ejemplos:

- Histogramas para analizar distribuciones.
- Diagramas de caja para examinar dispersión y valores atípicos.
- Gráficos de dispersión para estudiar relaciones entre variables.
- Gráficos de líneas para observar tendencias temporales.
- Mapas de calor para representar relaciones o matrices de correlación.

### Correlación y causalidad

Una correlación indica que dos variables presentan una asociación estadística.

Sin embargo:

**Correlación no implica causalidad.**

Que dos variables cambien conjuntamente no demuestra que una provoque cambios en la otra.

Pueden existir variables adicionales, relaciones indirectas o coincidencias.

Esta distinción resulta especialmente importante cuando los resultados se utilizan para fundamentar decisiones.

---

## 4. Machine Learning

El **Machine Learning (aprendizaje automático)** es un campo de la inteligencia artificial que desarrolla métodos capaces de aprender patrones a partir de datos.

En lugar de definir manualmente todas las reglas necesarias para resolver un problema, se utilizan algoritmos que ajustan modelos a partir de ejemplos o estructuras presentes en los datos.

### 4.1. Aprendizaje supervisado

Utiliza datos que contienen ejemplos de entrada y resultados conocidos.

El objetivo es aprender una relación que permita estimar resultados para nuevas observaciones.

#### Clasificación

Consiste en predecir categorías.

Ejemplos:

- Estimar si un cliente podría abandonar una institución.
- Clasificar solicitudes según categorías de riesgo.
- Identificar transacciones que requieren revisión.

#### Regresión

Consiste en estimar valores numéricos.

Ejemplos:

- Estimar la demanda de un producto.
- Predecir volúmenes de operaciones.
- Estimar determinados indicadores financieros.

### 4.2. Aprendizaje no supervisado

Trabaja con datos que no necesariamente incluyen una variable objetivo conocida.

Busca identificar estructuras o patrones.

#### Clustering

Permite agrupar observaciones que presentan características similares.

Ejemplo:

Identificar segmentos de clientes con comportamientos semejantes.

#### Detección de anomalías

Permite identificar observaciones que se apartan de patrones habituales.

Ejemplo:

Detectar transacciones con características estadísticamente inusuales.

La detección de anomalías también puede abordarse mediante métodos supervisados o semisupervisados, según los datos disponibles.

**Importante:** una anomalía no demuestra por sí misma que exista fraude o comportamiento indebido.

---

## 5. EDA y Machine Learning: ¿cuál es la diferencia?

Aunque están relacionados, cumplen propósitos diferentes.

| Característica | EDA | Machine Learning |
|---|---|---|
| Objetivo principal | Comprender los datos | Aprender patrones para resolver una tarea |
| Enfoque | Exploración y descripción | Modelado y generalización |
| Preguntas habituales | ¿Qué está ocurriendo? | ¿Qué podemos estimar o identificar? |
| Técnicas | Estadística descriptiva y visualización | Algoritmos de aprendizaje |
| Resultado | Hallazgos, patrones e hipótesis | Modelos y estimaciones |
| Evaluación | Coherencia y validez del análisis | Métricas apropiadas y generalización |

### Ejemplo

Supongamos que analizamos un conjunto de datos de clientes bancarios.

**Con EDA podríamos investigar:**

- Cuál es la distribución de edades.
- Cuántos productos utiliza cada cliente.
- Qué porcentaje de clientes abandonó la institución.
- Qué características aparecen asociadas con el abandono.

**Con Machine Learning podríamos intentar:**

- Entrenar un modelo que estime la probabilidad de abandono.
- Evaluar su comportamiento con datos no utilizados durante el entrenamiento.
- Analizar si sus predicciones podrían apoyar una estrategia de retención.

El EDA ayuda a comprender el problema y los datos.

Machine Learning puede utilizar ese conocimiento para desarrollar soluciones predictivas.

Ambos forman parte de un proceso analítico más amplio.

---

## 6. El problema de los modelos que nunca generan valor

Uno de los grandes desafíos de la ciencia de datos es que **desarrollar un modelo técnicamente correcto no garantiza que llegue a utilizarse ni que produzca beneficios**.

Durante años, numerosas organizaciones desarrollaron capacidades avanzadas de análisis y Machine Learning.

Sin embargo, una parte importante de sus iniciativas encontró dificultades para convertirse en soluciones utilizadas dentro de los procesos de negocio.

### La desconexión entre tecnología y negocio

Una de las causas es la separación entre los especialistas técnicos y quienes conocen profundamente los procesos empresariales.

Los equipos de ciencia de datos pueden dominar:

- Programación.
- Estadística.
- Algoritmos.
- Entrenamiento de modelos.
- Evaluación de métricas.

Pero no siempre comprenden suficientemente:

- Qué decisiones necesita mejorar el negocio.
- Qué restricciones operativas existen.
- Cómo se utilizarán las predicciones.
- Qué consecuencias tienen los errores.
- Qué acciones concretas pueden realizarse con los resultados.

Al mismo tiempo, los especialistas del negocio pueden conocer perfectamente estos problemas sin disponer de las habilidades técnicas necesarias para desarrollar modelos.

### Ejemplo: predicción de abandono de clientes

Supongamos que un equipo desarrolla un modelo capaz de identificar clientes con alta probabilidad de abandonar una institución financiera.

El modelo obtiene excelentes métricas.

Pero aparecen algunas preguntas:

- ¿Quién recibirá las predicciones?
- ¿Con qué frecuencia?
- ¿Existe un proceso para intervenir?
- ¿Qué acciones pueden realizarse?
- ¿Cuánto cuesta intervenir?
- ¿Cómo sabremos si la intervención produjo un beneficio?

Si estas preguntas no fueron consideradas, el modelo puede terminar sin utilizarse.

### Evidencia de investigaciones

Una investigación publicada por MIT Sloan Management Review en 2021 analizó iniciativas de ciencia de datos en tres bancos privados de India.

El estudio identificó obstáculos que impedían obtener valor de las inversiones analíticas, incluyendo el desarrollo de soluciones sofisticadas que no respondían adecuadamente a necesidades empresariales.

En 2024, MIT Sloan también destacó la desconexión entre los especialistas técnicos que desarrollan modelos y los responsables de los procesos de negocio que deberían utilizarlos.

Estos estudios muestran que el éxito de Machine Learning requiere mucho más que entrenar algoritmos.

Necesita coordinación entre personas, procesos, tecnología y objetivos empresariales.

### El verdadero criterio de éxito

Un proyecto debe evaluarse considerando:

1. **Validez técnica:** ¿el análisis o modelo funciona correctamente?
2. **Relevancia:** ¿resuelve un problema real?
3. **Aplicabilidad:** ¿puede incorporarse a un proceso?
4. **Impacto:** ¿permite mejorar un resultado?
5. **Sostenibilidad:** ¿puede mantenerse y supervisarse a lo largo del tiempo?

> **Concepto clave:** Un modelo técnicamente excelente que nadie utiliza puede generar menos valor que una solución sencilla que mejora una decisión cotidiana.

---

## 7. La inteligencia artificial generativa y la nueva forma de trabajar

La inteligencia artificial generativa está transformando la manera en que las personas interactúan con los datos.

Tradicionalmente, muchas tareas analíticas requerían escribir código utilizando herramientas como:

- Python.
- Pandas.
- NumPy.
- Matplotlib.
- Scikit-learn.
- SQL.

Estas herramientas continúan siendo fundamentales.

Sin embargo, los asistentes y agentes de inteligencia artificial permiten abordar determinadas tareas mediante instrucciones en lenguaje natural.

Por ejemplo, podemos expresar objetivos como:

- Analizar la distribución de una variable.
- Identificar relaciones entre diferentes columnas.
- Generar visualizaciones.
- Investigar posibles anomalías.
- Comparar grupos.
- Explicar resultados estadísticos.
- Proponer enfoques para un problema predictivo.

Dependiendo de sus capacidades, un agente puede ayudar a generar código, ejecutar cálculos y presentar resultados.

### Del código al problema

El cambio no consiste en que la programación haya dejado de ser importante.

Consiste en que podemos comenzar por el problema que queremos resolver y utilizar la inteligencia artificial para colaborar en determinadas tareas de implementación.

Esto permite concentrar mayor atención en:

- Formular preguntas.
- Comprender los datos.
- Seleccionar métodos.
- Interpretar resultados.
- Validar conclusiones.
- Comunicar hallazgos.
- Conectar el análisis con decisiones.

### Una nueva oportunidad y un nuevo riesgo

La IA puede reducir el tiempo necesario para desarrollar determinados análisis.

Pero también puede facilitar la generación de soluciones que no responden a necesidades reales.

**Si antes podíamos invertir meses en construir un modelo que nadie necesitaba, ahora podemos construir un modelo que nadie necesita en cuestión de minutos.**

Por eso, la velocidad de implementación no reemplaza la comprensión del problema.

### El conocimiento profesional sigue siendo necesario

La IA puede proponer análisis y generar código.

Pero debemos comprobar:

- Que utiliza los datos correctos.
- Que comprende adecuadamente las variables.
- Que aplica métodos apropiados.
- Que los cálculos se ejecutaron realmente.
- Que los resultados son consistentes.
- Que las conclusiones están justificadas.

Cuando el código generado está disponible, también podemos inspeccionarlo, conservarlo y reutilizarlo.

Esto favorece el aprendizaje y la reproducibilidad, siempre que el código sea revisado, probado y adaptado al entorno correspondiente.

> **Concepto clave:** La inteligencia artificial puede acelerar el análisis, pero el profesional sigue siendo responsable de comprender, validar y contextualizar los resultados.

---

## 8. De los datos a las decisiones

La ciencia de datos produce valor cuando sus resultados pueden conectarse con decisiones y acciones concretas.

Consideremos nuevamente el ejemplo de abandono de clientes.

El proceso podría incluir:

1. **Problema:** identificar clientes con riesgo de abandono.
2. **Datos:** recopilar información histórica relevante.
3. **Exploración:** comprender patrones y relaciones.
4. **Modelado:** estimar probabilidades de abandono.
5. **Evaluación:** comprobar la confiabilidad y utilidad de las predicciones.
6. **Decisión:** determinar qué clientes podrían beneficiarse de una intervención.
7. **Acción:** implementar una estrategia de retención.
8. **Resultado:** evaluar si la intervención produjo el efecto esperado.

El modelo es solamente una parte del proceso.

Su utilidad depende de cómo se integra con las decisiones de la organización.

En entornos reales también deben considerarse restricciones operativas, privacidad, seguridad, gobernanza y supervisión.

---

## 9. Principios para trabajar con ciencia de datos asistida por IA

Durante esta capacitación utilizaremos los siguientes principios:

### Comenzar por el problema

Antes de elegir herramientas o algoritmos, definir qué queremos comprender o resolver.

### Comprender los datos

Investigar fuentes, variables, calidad, cobertura y limitaciones.

### Seleccionar métodos apropiados

No todos los problemas requieren Machine Learning ni modelos complejos.

### Validar los resultados

Comprobar cálculos, supuestos, métricas y conclusiones.

### Mantener la reproducibilidad

Documentar fuentes, transformaciones, parámetros y decisiones. Conservar el código generado cuando sea posible y esté autorizado.

### Incorporar conocimiento del negocio

Interpretar los resultados considerando el contexto y las consecuencias de utilizarlos.

### Priorizar el valor

Evaluar las soluciones por su contribución a decisiones y resultados, no solamente por su sofisticación técnica.

---

## 10. Conclusiones

La ciencia de datos es mucho más que programación, estadística o Machine Learning.

Es una disciplina orientada a transformar datos en conocimiento útil.

Su éxito depende de comprender los problemas, seleccionar métodos adecuados, trabajar con información confiable y conectar los resultados con decisiones concretas.

La inteligencia artificial generativa introduce nuevas posibilidades para acelerar el análisis y reducir determinadas barreras técnicas.

Sin embargo, también refuerza la necesidad de pensamiento crítico, conocimiento del negocio y validación.

**El objetivo no es construir más modelos. Es resolver mejores problemas.**

Y ese será el enfoque que utilizaremos durante el resto de la capacitación.

---

## Referencias

- *Se ha eliminado un vínculo potencialmente inseguro*
- [Why So Many Data Science Projects Fail to Deliver - MIT Sloan Management Review](https://sloanreview.mit.edu/article/why-so-many-data-science-projects-fail-to-deliver/)
- [Avoid ML Failures by Asking the Right Questions - MIT Sloan Management Review](https://sloanreview.mit.edu/article/avoid-ml-failures-by-asking-the-right-questions/)
- [The AI Playbook: 6 Steps for Launching Predictive AI Projects - MIT Sloan](https://mitsloan.mit.edu/ideas-made-to-matter/ai-playbook-6-steps-launching-predictive-ai-projects)
