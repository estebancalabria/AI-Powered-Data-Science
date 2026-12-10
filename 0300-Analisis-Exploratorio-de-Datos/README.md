# Análisis Exploratorio de Datos (EDA)

## Objetivos de aprendizaje

Al finalizar este módulo, los participantes podrán:

- Comprender el propósito del Análisis Exploratorio de Datos (Exploratory Data Analysis, EDA).
- Diferenciar el análisis exploratorio del modelado predictivo.
- Identificar los principales tipos de variables presentes en un dataset.
- Aplicar conceptos de estadística descriptiva para comprender distribuciones y comportamientos.
- Interpretar visualizaciones estadísticas.
- Identificar patrones, relaciones, valores atípicos y posibles problemas de calidad de datos.
- Comprender las diferencias entre correlación y causalidad.
- Reconocer el papel de Python y Matplotlib en la exploración de datos.
- Utilizar agentes de inteligencia artificial como asistentes para realizar análisis exploratorios.
- Evaluar críticamente los resultados producidos por herramientas de IA.

---

# 1. ¿Qué es el Análisis Exploratorio de Datos?

El **Análisis Exploratorio de Datos (Exploratory Data Analysis, EDA)** es un conjunto de técnicas estadísticas y visuales utilizadas para investigar, comprender y describir las características de un conjunto de datos.

Su objetivo principal es descubrir qué información contienen los datos antes de realizar análisis más complejos o desarrollar modelos predictivos.

EDA permite responder preguntas fundamentales:

- ¿Qué información tenemos?
- ¿Cómo están organizados los datos?
- ¿Qué representa cada variable?
- ¿Existen registros incompletos?
- ¿Cómo se distribuyen los valores?
- ¿Hay observaciones inusuales?
- ¿Existen relaciones entre variables?
- ¿Qué patrones merecen una investigación más profunda?

El análisis exploratorio combina estadísticas descriptivas, inspección de registros y visualizaciones.

No consiste simplemente en generar gráficos.

**EDA es un proceso de investigación mediante el cual intentamos comprender qué nos dicen los datos y qué preguntas deberíamos formular a continuación.**

## 1.1. ¿Por qué es importante?

Imaginemos que recibimos un archivo con miles de operaciones financieras.

Antes de desarrollar cualquier modelo, necesitamos comprender:

- Qué representa cada registro.
- Qué período cubren las operaciones.
- Qué tipos de transacciones existen.
- Cuál es el importe habitual.
- Si existen operaciones extraordinariamente elevadas.
- Si hay registros duplicados o incompletos.
- Si determinadas variables presentan relaciones interesantes.

Sin esta exploración inicial, podríamos seleccionar métodos inapropiados o interpretar incorrectamente los resultados.

Por ejemplo, una transacción de un millón de dólares podría parecer extraordinaria dentro de una cuenta personal, pero completamente habitual dentro de determinadas operaciones corporativas.

**Un valor inusual solamente puede interpretarse correctamente cuando comprendemos su contexto.**

---

# 2. Comprender la estructura de un dataset

Antes de calcular estadísticas, necesitamos conocer cómo está organizado el conjunto de datos.

Generalmente, los datasets tabulares contienen:

- **Filas:** representan observaciones o registros.
- **Columnas:** representan variables o características.
- **Valores:** contienen la información correspondiente a cada observación.

Por ejemplo, un dataset bancario podría incluir:

| Cliente | Edad | Saldo | Producto | Activo |
|---|---:|---:|---|---|
| C001 | 35 | 15000 | Cuenta corriente | Sí |
| C002 | 52 | 85000 | Inversiones | Sí |
| C003 | 28 | 3200 | Cuenta de ahorro | No |
| C004 | 44 | 42000 | Cuenta corriente | Sí |

Este ejemplo contiene cinco variables y cuatro observaciones.

## 2.1. Tipos de variables

Comprender los tipos de variables es fundamental para seleccionar estadísticas y visualizaciones apropiadas.

### Variables numéricas

Representan cantidades o magnitudes.

Pueden clasificarse en:

**Discretas**

Representan valores contables.

Ejemplos:

- Cantidad de operaciones.
- Número de productos contratados.
- Cantidad de reclamos.

**Continuas**

Representan magnitudes que pueden tomar valores dentro de un intervalo.

Ejemplos:

- Saldo de una cuenta.
- Importe de una operación.
- Tiempo de procesamiento.

### Variables categóricas

Representan clases o categorías.

**Nominales**

No tienen un orden natural.

Ejemplos:

- Tipo de producto.
- Canal de atención.
- Categoría de operación.

**Ordinales**

Representan categorías con un orden definido.

Ejemplos:

- Riesgo bajo, medio o alto.
- Nivel de satisfacción.
- Prioridad de atención.

### Variables temporales

Representan fechas, horas o períodos.

Ejemplos:

- Fecha de apertura de una cuenta.
- Hora de una transacción.
- Mes de facturación.

Las variables temporales permiten investigar tendencias, estacionalidad y cambios de comportamiento.

### Identificadores

Algunas columnas contienen números o códigos que identifican registros.

Por ejemplo:

- ID de cliente.
- Número de transacción.
- Código de operación.

Aunque puedan contener números, no necesariamente representan magnitudes.

Calcular el promedio de los identificadores de clientes generalmente carece de sentido.

**El tipo de dato almacenado no siempre coincide con el significado estadístico de la variable.**

---

# 3. Calidad de datos

Antes de interpretar resultados, debemos comprobar que los datos sean adecuados para el análisis.

Los problemas de calidad pueden producir conclusiones incorrectas incluso cuando utilizamos técnicas estadísticas apropiadas.

## 3.1. Valores faltantes

Un valor faltante representa información que no está disponible.

Puede aparecer porque:

- El dato nunca fue registrado.
- El campo era opcional.
- Ocurrió un error de integración.
- La información no aplica a determinada observación.
- El dato fue eliminado por razones de privacidad.

No todos los valores faltantes deben tratarse de la misma manera.

Por ejemplo, un campo vacío correspondiente al ingreso de un cliente podría significar que la información no fue proporcionada.

Pero también podría representar un error del sistema.

Antes de eliminar registros o reemplazar valores, necesitamos comprender por qué faltan.

## 3.2. Registros duplicados

Un dataset puede contener registros repetidos.

Sin embargo, debemos distinguir entre:

- Duplicados producidos por errores.
- Registros legítimos que comparten características.

Dos transacciones con el mismo importe no necesariamente son duplicados.

Para identificarlos correctamente, necesitamos comprender qué campos determinan la identidad de una operación.

## 3.3. Inconsistencias

Los datos pueden contener valores expresados de diferentes maneras.

Por ejemplo:

- `Activo`
- `ACTIVO`
- `activo`
- `A`

Si representan la misma categoría, deberían normalizarse antes de realizar determinados análisis.

También pueden existir diferencias de unidades, formatos de fecha o monedas.

## 3.4. Valores imposibles o incorrectos

Algunos registros pueden contener valores que contradicen las reglas del dominio.

Ejemplos:

- Edades negativas.
- Fechas futuras en operaciones históricas.
- Importes expresados en unidades incorrectas.
- Porcentajes fuera de sus rangos válidos.

Detectar estos problemas requiere combinar validaciones técnicas con conocimiento del negocio.

---

# 4. Estadística descriptiva

La estadística descriptiva permite resumir las principales características de un conjunto de datos.

En lugar de examinar individualmente miles de observaciones, utilizamos medidas que representan aspectos importantes de su comportamiento.

## 4.1. Medidas de tendencia central

### Media

La media aritmética representa el promedio de los valores.

Se calcula sumando todas las observaciones y dividiendo el resultado por la cantidad de valores.

Por ejemplo, consideremos los siguientes importes:

100, 120, 130, 150 y 500.

La media es:

**200**

Sin embargo, cuatro de los cinco valores son inferiores a 200.

Esto ocurre porque el valor de 500 influye considerablemente en el promedio.

### Mediana

La mediana representa el valor central de una distribución ordenada.

En nuestro ejemplo:

100, 120, 130, 150, 500.

La mediana es:

**130**

La mediana es menos sensible a valores extremos que la media.

Por eso, suele resultar útil cuando trabajamos con distribuciones asimétricas, como ingresos, patrimonios o importes de operaciones.

### Moda

La moda representa el valor que aparece con mayor frecuencia.

Puede utilizarse tanto con variables numéricas como categóricas.

Por ejemplo, podemos identificar:

- El producto financiero más utilizado.
- El canal de atención más frecuente.
- La categoría de operación predominante.

Una distribución puede tener una moda, varias o ninguna moda única.

---

# 5. Medidas de dispersión

Las medidas de tendencia central no describen completamente una distribución.

Dos conjuntos de datos pueden tener el mismo promedio y comportamientos muy diferentes.

Las medidas de dispersión permiten comprender cuánto varían los valores.

## 5.1. Rango

El rango representa la diferencia entre el valor máximo y el mínimo.

**Rango = Máximo - Mínimo**

Es sencillo de calcular, pero puede verse muy afectado por valores extremos.

## 5.2. Varianza

La varianza mide la dispersión de los valores respecto de su media mediante el promedio de desviaciones cuadráticas, con una fórmula que depende de si trabajamos con una población o una muestra.

Una varianza elevada indica mayor dispersión.

Su principal limitación interpretativa es que se expresa en unidades al cuadrado.

## 5.3. Desviación estándar

La desviación estándar es la raíz cuadrada de la varianza.

Permite expresar la dispersión en las mismas unidades que los datos originales.

Por ejemplo, si analizamos importes de transacciones expresados en dólares, la desviación estándar también estará expresada en dólares.

Una desviación estándar elevada puede indicar una mayor variabilidad.

Sin embargo, su interpretación depende de la escala y de la distribución de los datos.

## 5.4. Percentiles y cuartiles

Los percentiles permiten dividir una distribución ordenada según proporciones acumuladas.

Algunos percentiles especialmente utilizados son:

- **P25:** primer cuartil.
- **P50:** mediana.
- **P75:** tercer cuartil.
- **P90:** percentil 90.
- **P95:** percentil 95.

Por ejemplo, si el percentil 95 de los importes de operaciones es de 10.000 dólares, aproximadamente el 95 % de las operaciones tienen importes iguales o inferiores a ese valor, según el método de cálculo utilizado.

Los percentiles son especialmente útiles para comprender distribuciones asimétricas y establecer umbrales de análisis.

## 5.5. Rango intercuartílico

El rango intercuartílico (IQR) representa la diferencia entre el tercer y el primer cuartil.

**IQR = Q3 - Q1**

Describe la dispersión del 50 % central de las observaciones.

También se utiliza como referencia para identificar posibles valores atípicos.

---

# 6. Distribuciones de datos

Una distribución describe cómo se reparten los valores de una variable.

Comprender las distribuciones permite identificar concentraciones, asimetrías, valores extremos y comportamientos inesperados.

## 6.1. Distribución normal

La distribución normal es una distribución continua, simétrica y con forma de campana.

Tiene propiedades matemáticas que resultan útiles en numerosos métodos estadísticos.

Sin embargo, no debemos asumir que nuestros datos siguen una distribución normal.

Muchas variables financieras presentan distribuciones asimétricas o colas pronunciadas.

## 6.2. Distribuciones asimétricas

Una distribución es asimétrica cuando sus valores no se distribuyen de manera equilibrada alrededor del centro.

**Asimetría positiva**

Presenta una cola más extensa hacia valores elevados.

Es habitual encontrar este comportamiento en variables como ingresos o importes de operaciones.

**Asimetría negativa**

Presenta una cola más extensa hacia valores bajos.

Puede aparecer cuando muchos valores se concentran cerca del límite superior de una escala.

## 6.3. Distribuciones multimodales

Una distribución multimodal presenta varios máximos locales.

Esto puede indicar la existencia de diferentes grupos o comportamientos dentro del dataset.

Por ejemplo, una distribución de importes podría combinar:

- Operaciones minoristas.
- Operaciones empresariales.
- Transferencias de alto valor.

En estos casos, analizar todos los registros como si pertenecieran a una única población puede ocultar diferencias importantes.

---

# 7. Visualización de datos

La visualización permite representar información mediante gráficos para facilitar la identificación de patrones.

Un gráfico apropiado puede revelar características que no resultan evidentes mediante estadísticas resumidas.

Sin embargo, elegir una visualización incorrecta puede producir interpretaciones engañosas.

## 7.1. Histogramas

Un histograma representa la distribución de una variable numérica mediante intervalos.

Permite observar:

- Concentraciones de valores.
- Asimetrías.
- Posibles valores extremos.
- Diferencias entre regiones de la distribución.

Por ejemplo, podemos construir un histograma de los importes de transacciones.

Esto permite investigar si la mayoría de las operaciones se concentra en importes bajos o si existen grupos diferenciados.

La cantidad y amplitud de los intervalos pueden modificar considerablemente la apariencia del gráfico.

## 7.2. Gráficos de barras

Los gráficos de barras permiten comparar categorías.

Por ejemplo:

- Cantidad de clientes por producto.
- Operaciones por canal.
- Reclamos por categoría.
- Transacciones por tipo.

Son especialmente útiles para variables categóricas.

## 7.3. Diagramas de dispersión

Un diagrama de dispersión (scatter plot) representa observaciones mediante dos variables numéricas.

Permite identificar:

- Relaciones positivas.
- Relaciones negativas.
- Agrupamientos.
- Patrones no lineales.
- Posibles valores atípicos.

Por ejemplo, podemos investigar la relación entre la antigüedad de un cliente y el saldo promedio de sus cuentas.

## 7.4. Diagramas de caja

Los diagramas de caja (boxplots) resumen una distribución utilizando cuartiles y otros elementos.

Permiten comparar:

- Medianas.
- Dispersión.
- Rangos intercuartílicos.
- Posibles valores atípicos.

Por ejemplo, podemos comparar la distribución de importes de operaciones entre diferentes categorías de clientes.

## 7.5. Mapas de calor

Los mapas de calor (heatmaps) utilizan colores para representar valores.

Una aplicación habitual consiste en visualizar matrices de correlación.

También pueden utilizarse para mostrar intensidades o frecuencias organizadas en filas y columnas.

## 7.6. Visualizaciones temporales

Los gráficos de líneas permiten observar la evolución de una variable a lo largo del tiempo.

Son útiles para investigar:

- Tendencias.
- Cambios de comportamiento.
- Estacionalidad.
- Variaciones de actividad.
- Eventos extraordinarios.

En datos financieros, resulta especialmente importante respetar el orden temporal y considerar los efectos de calendarios, horarios y períodos de actividad.

---

# 8. Análisis de relaciones entre variables

Una parte importante del EDA consiste en investigar si existen relaciones entre diferentes variables.

Estas relaciones pueden ayudarnos a formular hipótesis y seleccionar enfoques de análisis posteriores.

## 8.1. Correlación

La correlación permite medir determinados tipos de asociación entre variables.

Una de las medidas más conocidas es el coeficiente de correlación de Pearson.

Su valor se encuentra entre -1 y 1.

| Valor | Interpretación general |
|---|---|
| Cercano a 1 | Asociación lineal positiva fuerte. |
| Cercano a -1 | Asociación lineal negativa fuerte. |
| Cercano a 0 | Asociación lineal débil o inexistente. |

Estas interpretaciones corresponden a relaciones lineales.

Un coeficiente cercano a cero no significa necesariamente que las variables sean independientes.

Podría existir una relación no lineal que Pearson no detecte adecuadamente.

También existen otras medidas, como la correlación de Spearman, que resulta útil para analizar asociaciones monotónicas mediante rangos.

## 8.2. Correlación no implica causalidad

Uno de los errores más frecuentes consiste en interpretar una asociación estadística como una relación de causa y efecto.

Supongamos que encontramos una correlación entre el saldo de una cuenta y la cantidad de productos contratados.

Esto no demuestra que contratar más productos provoque un aumento del saldo.

Podrían intervenir otros factores, como:

- Nivel de ingresos.
- Antigüedad del cliente.
- Segmento comercial.
- Características demográficas.
- Tipo de relación con la institución.

Estas variables pueden influir sobre ambas características.

Por lo tanto:

**Encontrar una relación estadística no demuestra que modificar una variable provoque cambios en otra.**

Establecer causalidad requiere métodos y diseños apropiados.

---

# 9. Valores atípicos y anomalías

Los valores atípicos (outliers) son observaciones que se apartan considerablemente del comportamiento habitual de una distribución.

Pueden aparecer por diferentes motivos:

- Errores de registro.
- Problemas de procesamiento.
- Eventos excepcionales.
- Cambios de comportamiento.
- Observaciones legítimas poco frecuentes.

No todos los valores atípicos representan errores.

## 9.1. Identificación mediante IQR

Un criterio exploratorio habitual consiste en considerar posibles valores atípicos aquellos que se encuentran fuera de los siguientes límites:

**Límite inferior = Q1 - 1,5 × IQR**

**Límite superior = Q3 + 1,5 × IQR**

Este procedimiento es una regla heurística.

No demuestra que una observación sea incorrecta o anómala desde una perspectiva de negocio.

## 9.2. Valores atípicos en instituciones financieras

Una operación de importe elevado podría representar:

- Una transferencia corporativa legítima.
- Una operación excepcional.
- Un error de registro.
- Una actividad que requiere revisión.

La interpretación depende del contexto.

Por eso, antes de eliminar un valor extremo o clasificarlo como sospechoso, debemos comprender su significado.

**Un valor atípico no es necesariamente un error, y una anomalía no demuestra fraude.**

---

# 10. Análisis de variables categóricas

No todos los análisis exploratorios se realizan sobre variables numéricas.

Las variables categóricas también contienen información importante.

Podemos analizarlas mediante:

- Conteos de frecuencia.
- Porcentajes.
- Tablas de contingencia.
- Gráficos de barras.
- Comparaciones entre grupos.

## 10.1. Tablas de frecuencia

Una tabla de frecuencia permite identificar cuántas observaciones pertenecen a cada categoría.

Por ejemplo, podemos analizar la cantidad de clientes por tipo de producto.

## 10.2. Tablas de contingencia

Las tablas de contingencia permiten estudiar la distribución conjunta de dos variables categóricas.

Por ejemplo:

- Tipo de producto y estado de actividad.
- Canal de atención y categoría de reclamo.
- Segmento de cliente y contratación de servicios.

Es importante distinguir entre frecuencias absolutas y porcentajes.

Si un segmento contiene muchos más clientes que otro, comparar solamente cantidades puede resultar engañoso.

En esos casos, las proporciones permiten realizar comparaciones más adecuadas.

---

# 11. Introducción a Python para el análisis de datos

Python es uno de los lenguajes de programación más utilizados en ciencia de datos.

Su ecosistema incluye bibliotecas especializadas para procesamiento, estadística, visualización y Machine Learning.

Entre las más conocidas encontramos:

| Biblioteca | Propósito |
|---|---|
| Pandas | Manipulación y análisis de datos tabulares. |
| NumPy | Operaciones numéricas y trabajo con arrays. |
| Matplotlib | Creación de visualizaciones. |
| Seaborn | Visualización estadística de alto nivel. |
| SciPy | Métodos científicos y estadísticos. |
| Scikit-learn | Algoritmos y herramientas de Machine Learning. |

No es necesario dominar todas estas bibliotecas para comprender los principios del análisis exploratorio.

Sin embargo, conocer sus funciones permite interpretar mejor los procedimientos utilizados por herramientas de inteligencia artificial.

## 11.1. ¿Qué es Matplotlib?

Matplotlib es una biblioteca de Python utilizada para crear gráficos.

Permite generar visualizaciones como:

- Histogramas.
- Gráficos de barras.
- Diagramas de dispersión.
- Gráficos de líneas.
- Diagramas de caja.

También permite configurar títulos, ejes, escalas, leyendas y otros elementos visuales.

Matplotlib representa una herramienta importante dentro del ecosistema tradicional de ciencia de datos.

La disponibilidad de esta biblioteca dentro de un agente de IA depende de las capacidades y restricciones de su entorno de ejecución.

---

# 12. EDA asistido por agentes de Inteligencia Artificial

La inteligencia artificial generativa está transformando la manera en que realizamos análisis exploratorios.

Tradicionalmente, necesitábamos escribir consultas o código para calcular estadísticas y construir visualizaciones.

Hoy podemos utilizar lenguaje natural para expresar nuestros objetivos analíticos.

Por ejemplo:

*Quiero comprender la distribución de los importes de estas operaciones.*

*Identificá qué variables contienen valores faltantes.*

*Compará el comportamiento de las transacciones entre diferentes categorías.*

*Investigá si existen relaciones interesantes entre las variables.*

*Proponé visualizaciones que permitan comprender mejor este dataset.*

Un agente de IA puede colaborar en estas actividades, dependiendo de sus herramientas y permisos.

## 12.1. El agente Analyst

El agente Analyst de Microsoft 365 Copilot está orientado a asistir en tareas de análisis de datos.

Puede ayudar a formular y desarrollar análisis sobre información proporcionada o accesible dentro de las capacidades habilitadas del entorno.

Entre las actividades que podemos explorar se encuentran:

- Comprensión de la estructura de datos.
- Cálculo de estadísticas descriptivas.
- Investigación de distribuciones.
- Comparación de variables.
- Generación de visualizaciones.
- Explicación de hallazgos.

Cuando el entorno permite generar y ejecutar código, también podemos examinar cómo se realizaron determinados cálculos.

Sin embargo, no debemos asumir que todas las bibliotecas, opciones de ejecución o mecanismos de exportación estarán disponibles en cualquier configuración.

## 12.2. Del resultado al código reutilizable

Una ventaja de los entornos de análisis asistidos por IA es la posibilidad de estudiar el procedimiento utilizado para obtener un resultado.

Cuando el código generado está disponible, podemos:

1. Examinarlo.
2. Comprender las transformaciones.
3. Revisar los cálculos.
4. Identificar las bibliotecas utilizadas.
5. Conservarlo para futuras investigaciones.
6. Adaptarlo a otros conjuntos de datos.

Esto permite que el trabajo con agentes también contribuya al aprendizaje de herramientas tradicionales de ciencia de datos.

**La inteligencia artificial no solamente puede producir resultados. También puede ayudarnos a comprender cómo se obtienen.**

---

# 13. Validación de resultados generados por IA

Utilizar inteligencia artificial para realizar EDA no elimina la necesidad de validar los resultados.

Los agentes pueden interpretar incorrectamente datos, seleccionar métodos inapropiados o producir conclusiones que no están suficientemente respaldadas.

Por eso, debemos comprobar:

### Datos utilizados

- ¿Se utilizó el archivo correcto?
- ¿Se analizaron todas las observaciones relevantes?
- ¿Se aplicaron filtros?
- ¿Existen valores faltantes?
- ¿Se interpretaron correctamente las columnas?

### Procedimientos

- ¿Qué cálculos se realizaron?
- ¿Qué transformaciones se aplicaron?
- ¿Qué métodos estadísticos se utilizaron?
- ¿Podemos inspeccionar el procedimiento?

### Resultados

- ¿Los valores son coherentes?
- ¿Las visualizaciones representan correctamente los datos?
- ¿Existen conclusiones que exceden la evidencia disponible?
- ¿Se están confundiendo asociaciones con relaciones causales?

### Interpretación

- ¿Qué significa el resultado dentro del contexto del negocio?
- ¿Qué limitaciones tiene?
- ¿Qué información adicional necesitamos?
- ¿Qué decisiones podría ayudar a fundamentar?

**La velocidad de análisis no reemplaza la calidad del razonamiento.**

---

# 14. Dataset de referencia: Titanic

Uno de los conjuntos de datos más utilizados para introducir conceptos de análisis exploratorio y Machine Learning es el dataset de pasajeros del Titanic.

Este dataset contiene información histórica sobre pasajeros y su supervivencia.

Según la versión utilizada, puede incluir variables como:

- Identificador del pasajero.
- Edad.
- Clase del boleto.
- Tarifa pagada.
- Cantidad de familiares a bordo.
- Puerto de embarque.
- Supervivencia.

El dataset permite explorar diferentes tipos de variables y relaciones.

Por ejemplo:

- Distribución de edades.
- Cantidad de pasajeros por clase.
- Distribución de tarifas.
- Porcentaje de supervivencia.
- Diferencias de supervivencia entre grupos.
- Relaciones entre variables numéricas y categóricas.

## 14.1. Preguntas exploratorias

Podemos formular preguntas como:

- ¿Cuál era la edad promedio de los pasajeros?
- ¿Existen diferencias entre media y mediana?
- ¿Cómo se distribuían las tarifas?
- ¿Qué proporción de pasajeros sobrevivió?
- ¿Existen diferencias en las tasas de supervivencia entre clases?
- ¿Qué variables presentan valores faltantes?
- ¿Qué relaciones merecen una investigación posterior?

Estas preguntas permiten aplicar los conceptos de estadística descriptiva, distribuciones y visualización.

## 14.2. Del EDA al Machine Learning

El dataset también permite introducir posteriormente un problema de clasificación.

Podemos utilizar características de los pasajeros para investigar si es posible construir un modelo que estime la supervivencia.

Sin embargo, antes de desarrollar ese modelo, necesitamos comprender los datos.

Por ejemplo:

- Qué variables están disponibles.
- Cuáles contienen valores faltantes.
- Qué relaciones observamos.
- Qué transformaciones podrían ser necesarias.
- Qué limitaciones tiene la información histórica.

Este ejemplo permite mostrar cómo el análisis exploratorio prepara el camino para el modelado predictivo.

El dataset deberá obtenerse desde una fuente aprobada antes de realizar actividades prácticas.

---

# 15. Conclusiones

El Análisis Exploratorio de Datos es una etapa fundamental del proceso de ciencia de datos.

Permite comprender la estructura, calidad y comportamiento de la información antes de seleccionar técnicas más complejas.

Mediante estadísticas descriptivas y visualizaciones podemos identificar patrones, distribuciones, relaciones y observaciones que merecen una investigación posterior.

Sin embargo, los resultados exploratorios deben interpretarse cuidadosamente.

Una correlación no demuestra causalidad.

Un valor atípico no representa necesariamente un error.

Una anomalía no constituye evidencia suficiente de fraude.

Y una visualización convincente no garantiza que los datos hayan sido interpretados correctamente.

La inteligencia artificial puede ayudarnos a acelerar estas actividades, generar código y explorar diferentes perspectivas.

Pero el conocimiento del negocio, la estadística y el pensamiento crítico siguen siendo esenciales.

**El objetivo del EDA no es producir la mayor cantidad posible de gráficos o estadísticas.**

**Es comprender mejor los datos para formular mejores preguntas y tomar decisiones mejor fundamentadas.**

---

# Conceptos clave

- **EDA:** Análisis Exploratorio de Datos.
- **Variable:** característica registrada sobre una observación.
- **Estadística descriptiva:** técnicas para resumir información.
- **Media:** promedio aritmético.
- **Mediana:** valor central de una distribución ordenada.
- **Desviación estándar:** medida de dispersión.
- **Percentil:** valor que representa una posición dentro de una distribución.
- **IQR:** rango intercuartílico.
- **Distribución:** comportamiento de los valores de una variable.
- **Histograma:** visualización de frecuencias por intervalos.
- **Scatter plot:** diagrama de dispersión.
- **Boxplot:** diagrama de caja.
- **Correlación:** medida de asociación estadística.
- **Causalidad:** relación de causa y efecto.
- **Outlier:** observación que se aparta de un patrón habitual.
- **Matplotlib:** biblioteca de visualización de Python.
- **Pandas:** biblioteca de manipulación y análisis de datos.
- **Analyst:** agente de Microsoft 365 Copilot orientado a tareas de análisis de datos.

