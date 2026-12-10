# Clustering
# Clustering en Machine Learning

## Objetivos de aprendizaje

Al finalizar este módulo, los participantes podrán:

- Comprender qué es clustering y su relación con el aprendizaje no supervisado.
- Diferenciar clustering de clasificación y regresión.
- Reconocer las principales aplicaciones del agrupamiento de datos.
- Comprender cómo los algoritmos identifican grupos de observaciones similares.
- Conocer los principales algoritmos de clustering y sus características.
- Comprender el funcionamiento de K-Means, DBSCAN y clustering jerárquico.
- Identificar la importancia de seleccionar y escalar correctamente las variables.
- Comprender cómo determinar una cantidad apropiada de clusters.
- Interpretar métricas como Silhouette Score y Davies-Bouldin Index.
- Visualizar e interpretar agrupamientos.
- Reconocer las limitaciones del clustering.
- Comprender cómo los agentes de IA pueden asistir en la identificación e interpretación de segmentos.

---

# 1. ¿Qué es Clustering?

El **Clustering (agrupamiento)** es una técnica de Machine Learning utilizada para identificar grupos de observaciones que presentan características similares.

Pertenece principalmente al **aprendizaje no supervisado (Unsupervised Learning)**.

A diferencia del aprendizaje supervisado, no disponemos de una variable objetivo que indique previamente a qué grupo pertenece cada observación.

El algoritmo intenta descubrir estructuras a partir de las características de los datos.

Por ejemplo, una institución financiera podría analizar miles de clientes utilizando información sobre:

- Saldo promedio.
- Cantidad de productos contratados.
- Frecuencia de operaciones.
- Volumen de transacciones.
- Utilización de canales digitales.
- Antigüedad como cliente.

Un algoritmo de clustering podría identificar grupos de clientes con comportamientos similares.

Posteriormente, los especialistas del negocio podrían interpretar las características de esos grupos.

**El clustering permite descubrir estructuras en los datos sin definir previamente las categorías que queremos encontrar.**

---

# 2. Diferencias entre Clasificación, Regresión y Clustering

Aunque las tres técnicas forman parte de Machine Learning, resuelven problemas diferentes.

| Característica | Clasificación | Regresión | Clustering |
|---|---|---|---|
| Tipo de aprendizaje | Supervisado | Supervisado | No supervisado |
| Objetivo | Predecir categorías | Estimar valores numéricos | Identificar grupos |
| Variable objetivo | Categórica | Numérica | No existe una etiqueta objetivo |
| Resultado | Clase predicha | Valor estimado | Grupo o cluster |
| Ejemplo bancario | Predecir incumplimiento | Estimar operaciones mensuales | Agrupar clientes por comportamiento |
| Evaluación | Accuracy, Precision, Recall, F1 | MAE, RMSE, R² | Silhouette, Davies-Bouldin y análisis de grupos |

### Ejemplo

Supongamos que tenemos información sobre 10.000 clientes bancarios.

**Clasificación**

Queremos predecir si un cliente abandonará el banco.

Necesitamos ejemplos históricos donde conozcamos cuáles clientes abandonaron.

**Regresión**

Queremos estimar el saldo promedio futuro de un cliente.

Necesitamos ejemplos históricos con valores numéricos conocidos.

**Clustering**

Queremos descubrir si existen grupos de clientes con comportamientos financieros similares.

No necesitamos conocer previamente las categorías.

El algoritmo intentará identificar agrupamientos utilizando las características disponibles.

---

# 3. ¿Qué es un Cluster?

Un **cluster** es un conjunto de observaciones agrupadas según algún criterio de similitud.

En muchos algoritmos buscamos que:

- Las observaciones dentro de un mismo grupo sean relativamente similares.
- Las observaciones pertenecientes a grupos diferentes presenten diferencias relevantes.

Sin embargo, el significado de similitud depende del algoritmo y de la medida utilizada.

Por ejemplo, podemos considerar similares a dos clientes porque:

- Tienen saldos promedio parecidos.
- Realizan cantidades similares de operaciones.
- Utilizan los mismos canales.
- Mantienen una cantidad semejante de productos.

La selección de características determina qué entendemos por similitud.

**Dos clientes pueden ser similares desde una perspectiva financiera y muy diferentes desde una perspectiva transaccional.**

Por eso, antes de aplicar clustering debemos comprender qué comportamiento queremos investigar.

---

# 4. Aplicaciones del Clustering

El clustering puede utilizarse en diferentes problemas.

## 4.1. Segmentación de clientes

Permite descubrir grupos de clientes con características similares.

Por ejemplo:

- Clientes con alta actividad transaccional.
- Clientes con saldos elevados y pocas operaciones.
- Clientes con alta utilización digital.
- Clientes con pocos productos y baja actividad.

Estos grupos podrían ayudar a comprender mejor diferentes patrones de comportamiento.

## 4.2. Segmentación de sucursales

Podemos agrupar sucursales según:

- Cantidad de clientes.
- Volumen de operaciones.
- Cantidad de empleados.
- Utilización de canales.
- Productos comercializados.

Esto puede ayudar a identificar sucursales con características operativas similares.

## 4.3. Análisis de productos

Podemos investigar qué productos presentan patrones de utilización semejantes.

## 4.4. Exploración de comportamientos transaccionales

Podemos identificar grupos de cuentas con diferentes niveles de actividad.

## 4.5. Identificación de observaciones aisladas

Algunos algoritmos pueden identificar observaciones que no pertenecen claramente a grupos densos.

Esto puede resultar útil durante investigaciones exploratorias.

Sin embargo, clustering y detección de anomalías no son exactamente lo mismo.

---

# 5. ¿Cómo funciona el Clustering?

El proceso general consiste en representar las observaciones mediante un conjunto de características y aplicar un algoritmo que identifique agrupamientos.

Por ejemplo, cada cliente podría representarse mediante:

`X = [SaldoPromedio, TransaccionesMensuales, CantidadProductos, OperacionesDigitales]`

El algoritmo utiliza estas características para identificar similitudes.

Dependiendo del método, puede utilizar:

- Distancias entre observaciones.
- Densidad de puntos.
- Relaciones jerárquicas.
- Modelos probabilísticos.

El resultado puede ser una asignación de grupo para cada observación.

Por ejemplo:

| Cliente | Cluster |
|---|---|
| C001 | 0 |
| C002 | 2 |
| C003 | 1 |
| C004 | 0 |
| C005 | 2 |

Los números de cluster son identificadores arbitrarios.

**El cluster 2 no es necesariamente mejor, más importante ni más riesgoso que el cluster 1.**

El significado de cada grupo debe investigarse posteriormente.

---

# 6. Distancias y similitud

Muchos algoritmos de clustering utilizan medidas de distancia para determinar qué observaciones son similares.

## 6.1. Distancia euclidiana

La distancia euclidiana representa la distancia geométrica entre dos puntos.

Para dos variables:

**d(A,B) = √[(x₂ - x₁)² + (y₂ - y₁)²]**

Es una de las medidas más utilizadas.

## 6.2. Distancia Manhattan

La distancia Manhattan suma las diferencias absolutas entre las coordenadas.

**d(A,B) = |x₂ - x₁| + |y₂ - y₁|**

## 6.3. Otras medidas

También existen:

- Distancia coseno.
- Distancia de Mahalanobis.
- Distancia de Hamming.
- Medidas específicas para datos categóricos o mixtos.

La selección depende de las características de los datos y del algoritmo.

---

# 7. La importancia del escalado

Uno de los aspectos más importantes del clustering es la escala de las variables.

Supongamos que utilizamos:

| Variable | Rango aproximado |
|---|---|
| Edad | 18 a 80 |
| Cantidad de productos | 1 a 8 |
| Saldo promedio | 100 a 500.000 |
| Transacciones mensuales | 1 a 200 |

Si aplicamos un algoritmo basado en distancia euclidiana directamente sobre estos valores, el saldo promedio podría dominar el cálculo de distancias debido a su escala.

Esto puede provocar que el algoritmo agrupe principalmente según el saldo, ignorando parcialmente otras características.

Para evitarlo, podemos aplicar técnicas de escalado.

## 7.1. StandardScaler

Transforma las variables utilizando su media y desviación estándar.

El resultado tiene media aproximadamente cero y desviación estándar uno para cada característica, cuando corresponde.

## 7.2. MinMaxScaler

Transforma los valores a un intervalo definido, habitualmente entre cero y uno.

## 7.3. RobustScaler

Utiliza estadísticas menos sensibles a valores extremos, como la mediana y el rango intercuartílico.

### Consideración importante

No existe una técnica de escalado universalmente mejor.

La elección depende de:

- Las distribuciones.
- Los valores extremos.
- Las características utilizadas.
- El algoritmo seleccionado.

**En clustering, la preparación de los datos puede cambiar completamente los grupos identificados.**

---

# 8. Principales algoritmos de Clustering

Entre los algoritmos más conocidos encontramos:

- K-Means.
- DBSCAN.
- HDBSCAN.
- Clustering jerárquico.
- Gaussian Mixture Models.
- Mean Shift.
- Spectral Clustering.
- BIRCH.

Cada algoritmo utiliza un enfoque diferente para identificar agrupamientos.

---

# 9. K-Means

**K-Means** es uno de los algoritmos de clustering más conocidos.

Busca dividir las observaciones en una cantidad determinada de grupos.

Cada grupo se representa mediante un centroide.

## 9.1. ¿Qué es un centroide?

Un centroide representa el centro de un grupo según las características utilizadas.

En K-Means, corresponde al promedio de las observaciones asignadas al cluster.

## 9.2. Funcionamiento

El algoritmo sigue un proceso iterativo:

1. Selecciona una cantidad de clusters `K`.
2. Inicializa los centroides.
3. Asigna cada observación al centroide más cercano.
4. Recalcula los centroides.
5. Repite el procedimiento hasta alcanzar un criterio de convergencia.

El objetivo habitual es minimizar la suma de las distancias cuadráticas entre las observaciones y sus centroides.

## 9.3. Ejemplo bancario

Supongamos que analizamos clientes utilizando:

- Saldo promedio.
- Cantidad de operaciones mensuales.

K-Means podría identificar tres grupos:

**Cluster 0**

Clientes con saldos bajos y poca actividad.

**Cluster 1**

Clientes con saldos medios y actividad elevada.

**Cluster 2**

Clientes con saldos elevados y actividad moderada.

Estos perfiles son ilustrativos.

Los grupos reales dependerán de los datos utilizados.

## 9.4. Ventajas

- Es relativamente sencillo.
- Tiene buen rendimiento con numerosos datasets.
- Es fácil de explicar.
- Permite obtener centroides interpretables.
- Resulta útil como algoritmo inicial.

## 9.5. Limitaciones

- Necesita definir `K`.
- Es sensible a la escala.
- Puede verse afectado por valores extremos.
- Funciona mejor con grupos relativamente compactos.
- Puede producir resultados diferentes según la inicialización.

---

# 10. ¿Cómo elegir la cantidad de clusters?

Uno de los desafíos de K-Means consiste en seleccionar la cantidad de grupos.

No siempre conocemos de antemano cuántos clusters existen.

## 10.1. Método del codo (Elbow Method)

El método del codo consiste en entrenar K-Means utilizando diferentes valores de `K`.

Para cada valor calculamos una medida de dispersión interna, habitualmente la inercia.

La inercia representa la suma de las distancias cuadráticas entre las observaciones y los centroides asignados.

A medida que aumentamos la cantidad de clusters, la inercia normalmente disminuye.

El objetivo es identificar un punto donde agregar nuevos clusters produce mejoras cada vez menores.

Ese punto puede representar una cantidad razonable de grupos.

### Limitación

El codo no siempre aparece claramente.

Además, identificarlo puede requerir interpretación.

## 10.2. Silhouette Score

El **Silhouette Score** mide qué tan similar es una observación a las de su propio grupo en comparación con las de otros grupos.

Sus valores se encuentran entre -1 y +1.

| Valor | Interpretación general |
|---|---|
| Cercano a +1 | Observaciones relativamente bien agrupadas. |
| Cercano a 0 | Observaciones próximas a fronteras entre grupos. |
| Negativo | Posible asignación a un grupo menos apropiado. |

Un Silhouette Score elevado puede indicar una estructura de agrupamiento favorable.

Sin embargo, no demuestra automáticamente que los grupos tengan utilidad para el negocio.

---

# 11. DBSCAN

**DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** es un algoritmo que identifica grupos basados en densidad.

A diferencia de K-Means, no necesita definir previamente una cantidad exacta de clusters.

## 11.1. Funcionamiento conceptual

DBSCAN busca regiones donde existen observaciones relativamente cercanas entre sí.

Utiliza dos parámetros importantes:

- `eps`: distancia máxima para considerar observaciones vecinas.
- `min_samples`: cantidad mínima de observaciones requerida para formar una región densa.

El algoritmo identifica:

- Puntos centrales.
- Puntos de borde.
- Observaciones consideradas ruido.

## 11.2. Ventajas

- No requiere definir previamente `K`.
- Puede identificar grupos con formas irregulares.
- Puede señalar observaciones aisladas.
- Resulta útil para determinados patrones basados en densidad.

## 11.3. Limitaciones

- Es sensible a la selección de parámetros.
- Puede presentar dificultades cuando los grupos tienen densidades muy diferentes.
- Su desempeño depende de la distancia utilizada.
- Puede resultar menos efectivo en espacios de muchas dimensiones.

### Ejemplo bancario

Podríamos analizar cuentas según:

- Frecuencia de operaciones.
- Importe promedio.
- Cantidad de destinatarios.

DBSCAN podría identificar grupos de comportamientos frecuentes y algunas observaciones aisladas.

Sin embargo, **una observación identificada como ruido no demuestra que exista fraude o comportamiento indebido**.

---

# 12. HDBSCAN

**HDBSCAN (Hierarchical Density-Based Spatial Clustering of Applications with Noise)** es una extensión de los métodos basados en densidad.

Busca identificar agrupamientos mediante una estructura jerárquica de densidades.

## 12.1. Características

- Puede trabajar con grupos de densidades diferentes.
- No requiere establecer directamente una cantidad fija de clusters.
- Puede identificar observaciones que no pertenecen claramente a ningún grupo.
- Permite analizar estabilidad de agrupamientos.

## 12.2. Limitaciones

- Su funcionamiento es más complejo que K-Means.
- Requiere seleccionar parámetros.
- Puede ser más difícil de explicar.
- Su disponibilidad depende de las bibliotecas instaladas.

---

# 13. Clustering jerárquico

El **clustering jerárquico** construye una estructura de agrupamientos organizada en diferentes niveles.

Existen dos enfoques principales.

## 13.1. Aglomerativo

Comienza considerando cada observación como un grupo independiente.

Posteriormente, combina progresivamente los grupos más similares.

## 13.2. Divisivo

Comienza con todas las observaciones dentro de un único grupo.

Después divide progresivamente los grupos.

## 13.3. Dendrograma

Un **dendrograma** es una representación visual de la estructura jerárquica.

Permite observar cómo se combinan o separan los grupos.

### Ventajas

- Permite explorar diferentes niveles de agrupamiento.
- Puede proporcionar una representación visual intuitiva.
- No siempre requiere establecer inicialmente una cantidad definitiva de grupos.

### Limitaciones

- Puede ser costoso con datasets grandes.
- Los resultados dependen de la distancia y del método de enlace.
- Puede resultar sensible a valores extremos.

---

# 14. Gaussian Mixture Models

Los **Gaussian Mixture Models (GMM)** utilizan un enfoque probabilístico.

Representan los datos mediante una combinación de distribuciones gaussianas.

A diferencia de K-Means, pueden proporcionar probabilidades de pertenencia a diferentes componentes.

## 14.1. Clustering probabilístico

En lugar de asignar necesariamente una observación a un único grupo de manera determinista, podemos obtener probabilidades estimadas.

Por ejemplo:

| Cluster | Probabilidad |
|---|---:|
| 0 | 0,15 |
| 1 | 0,70 |
| 2 | 0,15 |

Esto permite representar incertidumbre en la asignación.

## 14.2. Ventajas

- Proporciona asignaciones probabilísticas.
- Puede representar grupos con diferentes formas elípticas.
- Permite modelar distribuciones más flexibles que K-Means.

## 14.3. Limitaciones

- Requiere seleccionar la cantidad de componentes.
- Depende de supuestos probabilísticos.
- Puede resultar sensible a la inicialización.
- Puede presentar problemas cuando los datos no se ajustan adecuadamente al modelo.

---

# 15. Otros algoritmos de Clustering

## 15.1. Mean Shift

Busca regiones de alta densidad desplazando iterativamente puntos hacia zonas donde se concentran observaciones.

Puede identificar grupos sin establecer directamente una cantidad fija de clusters.

Su desempeño depende de parámetros relacionados con el ancho de banda.

## 15.2. Spectral Clustering

Utiliza propiedades de matrices que representan similitudes entre observaciones.

Puede resultar útil cuando los grupos presentan estructuras difíciles de identificar mediante métodos tradicionales.

## 15.3. BIRCH

**Balanced Iterative Reducing and Clustering using Hierarchies** está diseñado para realizar agrupamiento de manera eficiente en determinados conjuntos de datos grandes.

Construye una representación compacta de los datos mediante estructuras jerárquicas.

---

# 16. Comparación de algoritmos

| Algoritmo | Requiere definir K | Identifica ruido | Característica principal |
|---|---|---|---|
| K-Means | Sí | No directamente | Agrupamiento mediante centroides. |
| DBSCAN | No | Sí | Agrupamiento por densidad. |
| HDBSCAN | No directamente | Sí | Jerarquía de densidades. |
| Jerárquico | Depende de cómo se obtengan los grupos finales | No directamente | Estructura de agrupamientos. |
| Gaussian Mixture | Requiere cantidad de componentes | No directamente | Asignación probabilística. |
| Mean Shift | No directamente | No necesariamente | Búsqueda de regiones densas. |
| Spectral Clustering | Habitualmente sí | No directamente | Similitud y métodos espectrales. |
| BIRCH | Puede configurarse | No directamente | Agrupamiento eficiente mediante estructuras compactas. |

**No existe un algoritmo universalmente mejor.**

La selección depende de las características de los datos y del tipo de estructura que queremos investigar.

---

# 17. El proceso de Clustering

Un proyecto de clustering comprende diferentes etapas.

## 17.1. Definir el objetivo

Antes de aplicar algoritmos debemos comprender qué queremos investigar.

Por ejemplo:

**Identificar grupos de clientes con patrones similares de utilización de servicios bancarios.**

Esto es diferente de intentar predecir una categoría conocida.

## 17.2. Seleccionar variables

Debemos identificar características relevantes.

Por ejemplo:

- Saldo promedio.
- Cantidad de productos.
- Frecuencia de operaciones.
- Actividad digital.

La selección determina qué entendemos por similitud.

## 17.3. Preparar datos

La preparación puede incluir:

- Tratamiento de valores faltantes.
- Eliminación de duplicados.
- Corrección de inconsistencias.
- Transformación de variables.
- Escalado.
- Tratamiento de valores extremos.

## 17.4. Seleccionar algoritmos

Podemos comenzar con K-Means y posteriormente comparar con otros enfoques.

## 17.5. Ajustar parámetros

Dependiendo del algoritmo, podemos necesitar configurar:

- Cantidad de clusters.
- Distancias.
- Densidades.
- Tamaños mínimos de grupos.
- Métodos de enlace.

## 17.6. Evaluar agrupamientos

Podemos utilizar métricas internas y analizar la estabilidad de los resultados.

## 17.7. Interpretar grupos

Debemos investigar qué caracteriza a cada cluster.

Por ejemplo:

- Promedio de saldo.
- Cantidad de operaciones.
- Uso de canales.
- Distribución de productos.

## 17.8. Validar utilidad

Finalmente, debemos determinar si los grupos encontrados tienen significado y utilidad para el negocio.

---

# 18. Métricas de evaluación de Clustering

En aprendizaje supervisado podemos comparar predicciones con etiquetas conocidas.

En clustering normalmente no disponemos de esas etiquetas.

Por eso, necesitamos otras formas de evaluación.

## 18.1. Silhouette Score

Mide separación y cohesión relativa de los grupos.

Valores más altos suelen indicar agrupamientos mejor definidos según la distancia utilizada.

## 18.2. Davies-Bouldin Index

Evalúa la similitud relativa entre clusters considerando dispersión interna y separación.

**Valores más bajos suelen representar agrupamientos más favorables según esta medida.**

## 18.3. Calinski-Harabasz Index

Compara la dispersión entre grupos con la dispersión dentro de los grupos.

En general, valores más altos pueden indicar una separación más favorable.

## 18.4. Inercia

En K-Means, la inercia representa la suma de distancias cuadráticas respecto de los centroides.

Es útil para analizar el comportamiento del algoritmo con diferentes cantidades de clusters.

Sin embargo, disminuye normalmente al aumentar K.

Por eso, no debemos utilizarla aisladamente para seleccionar la cantidad de grupos.

---

# 19. Visualización de Clusters

Las visualizaciones ayudan a interpretar los agrupamientos.

Entre las más utilizadas encontramos:

- Diagramas de dispersión.
- Gráficos de barras.
- Boxplots.
- Heatmaps.
- Gráficos de perfiles de clusters.

## 19.1. Scatter plots

Podemos representar dos variables y utilizar colores para identificar los clusters.

Por ejemplo:

- Eje X: saldo promedio.
- Eje Y: transacciones mensuales.
- Color: cluster asignado.

Esto permite observar si existen grupos diferenciados.

## 19.2. Comparación de perfiles

Podemos calcular estadísticas por cluster.

Por ejemplo:

| Cluster | Saldo promedio | Transacciones mensuales | Productos |
|---|---:|---:|---:|
| 0 | 2.500 | 12 | 1,5 |
| 1 | 18.000 | 85 | 3,2 |
| 2 | 65.000 | 25 | 4,1 |

*Valores ilustrativos.*

Estos perfiles permiten interpretar las diferencias entre grupos.

## 19.3. Reducción de dimensionalidad

Cuando tenemos muchas variables, podemos utilizar técnicas como:

- PCA.
- t-SNE.
- UMAP.

Estas técnicas permiten representar datos de alta dimensionalidad en espacios de dos o tres dimensiones.

Sin embargo, las distancias y separaciones observadas en una proyección pueden no representar perfectamente la estructura original.

---

# 20. Clustering y segmentación de clientes

La segmentación de clientes es una de las aplicaciones más conocidas del clustering.

Supongamos que analizamos información sobre:

- Saldos.
- Productos.
- Operaciones.
- Actividad digital.
- Antigüedad.

El algoritmo podría identificar grupos con diferentes patrones.

Por ejemplo:

**Grupo A: Clientes de baja actividad**

Pocos productos y bajo volumen transaccional.

**Grupo B: Clientes digitales activos**

Alta frecuencia de operaciones digitales.

**Grupo C: Clientes con saldos elevados**

Saldos altos y actividad transaccional moderada.

Estos perfiles deben surgir del análisis de los datos.

No deberían definirse arbitrariamente antes de examinar los resultados.

### ¿Qué hacemos con los clusters?

Podemos utilizarlos para:

- Comprender patrones.
- Formular hipótesis.
- Investigar necesidades.
- Comparar comportamientos.
- Diseñar análisis posteriores.

Sin embargo, encontrar grupos no significa automáticamente que debamos aplicar una estrategia comercial diferente a cada uno.

**Un cluster estadísticamente definido no representa necesariamente un segmento de negocio útil.**

---

# 21. Clustering y detección de anomalías

Algunos algoritmos de clustering pueden identificar observaciones aisladas.

Por ejemplo, DBSCAN puede clasificar determinados puntos como ruido.

Sin embargo, debemos distinguir:

**Clustering**

Busca identificar grupos de observaciones similares.

**Detección de anomalías**

Busca identificar observaciones que se apartan de un comportamiento considerado habitual.

Aunque pueden compartir técnicas, sus objetivos son diferentes.

Una observación aislada no constituye automáticamente evidencia de fraude.

Tampoco significa necesariamente que exista un error en los datos.

---

# 22. Limitaciones del Clustering

El clustering presenta diferentes desafíos.

## 22.1. Dependencia de las variables

Cambiar las características puede modificar completamente los grupos.

## 22.2. Sensibilidad al escalado

En algoritmos basados en distancias, las escalas pueden influir considerablemente.

## 22.3. Selección de parámetros

La cantidad de clusters, las distancias y otros parámetros afectan los resultados.

## 22.4. Interpretación subjetiva

Los grupos matemáticos no tienen necesariamente un significado evidente.

## 22.5. Estabilidad

Los resultados pueden cambiar cuando incorporamos nuevos registros o modificamos la muestra.

## 22.6. Utilidad de negocio

Una buena métrica de clustering no garantiza que los segmentos sean útiles.

Por eso, debemos combinar evaluación estadística con conocimiento del dominio.

---

# 23. Clustering asistido por Inteligencia Artificial

Los agentes de IA pueden colaborar durante diferentes etapas del análisis.

Por ejemplo:

- Explorar variables.
- Sugerir características relevantes.
- Explicar algoritmos.
- Generar código Python.
- Proponer técnicas de escalado.
- Ejecutar algoritmos cuando disponen de herramientas apropiadas.
- Calcular métricas.
- Generar visualizaciones.
- Describir perfiles de clusters.
- Ayudar a documentar resultados.

## 23.1. El agente Analyst

El agente Analyst de Microsoft 365 Copilot puede asistir en tareas de análisis de datos.

Según las capacidades habilitadas, puede colaborar en la generación y ejecución de código para explorar agrupamientos.

Sin embargo, debemos verificar:

- Qué algoritmo se utilizó.
- Qué variables fueron seleccionadas.
- Qué transformaciones se aplicaron.
- Qué parámetros se configuraron.
- Qué métricas se calcularon.
- Si el procedimiento realmente se ejecutó sobre los datos correctos.

No debemos asumir que todas las bibliotecas o algoritmos están disponibles en cualquier configuración.

## 23.2. Código reutilizable

Cuando el código Python está disponible, podemos:

- Inspeccionarlo.
- Comprender el escalado.
- Revisar el algoritmo.
- Examinar los parámetros.
- Analizar las métricas.
- Conservarlo.
- Adaptarlo a otros entornos.

El código generado debe revisarse y probarse antes de reutilizarse en procesos reales.

---

# 24. Clustering y decisiones de negocio

Un algoritmo puede identificar grupos claramente diferenciados y, aun así, no producir resultados útiles para la organización.

Por ejemplo, podríamos encontrar cinco clusters de clientes.

Pero necesitamos responder:

- ¿Qué caracteriza a cada grupo?
- ¿Las diferencias son relevantes?
- ¿Los grupos son estables?
- ¿Podemos interpretar sus características?
- ¿Qué decisiones podrían mejorar?
- ¿Qué acciones serían apropiadas?
- ¿Qué consecuencias tendría utilizar estos segmentos?

La interpretación requiere conocimiento del negocio.

También debemos considerar aspectos de privacidad, seguridad y gobernanza cuando trabajamos con información de clientes.

**El objetivo del clustering no es producir la mayor cantidad de grupos, sino descubrir estructuras que permitan comprender mejor los datos.**

---

# 25. Conclusiones

El clustering es una de las principales técnicas de aprendizaje no supervisado.

Permite identificar grupos de observaciones similares sin utilizar una variable objetivo conocida.

Entre sus algoritmos más importantes encontramos:

- K-Means.
- DBSCAN.
- HDBSCAN.
- Clustering jerárquico.
- Gaussian Mixture Models.
- Mean Shift.
- Spectral Clustering.
- BIRCH.

Cada algoritmo utiliza diferentes criterios para identificar agrupamientos.

La preparación de los datos, la selección de características y el escalado son fundamentales.

La evaluación puede incluir métricas como:

- Silhouette Score.
- Davies-Bouldin Index.
- Calinski-Harabasz Index.
- Inercia.

Sin embargo, ninguna métrica garantiza que los grupos tengan significado para el negocio.

La inteligencia artificial puede ayudarnos a aplicar algoritmos, visualizar resultados e interpretar agrupamientos.

Pero el conocimiento del dominio sigue siendo necesario para determinar su utilidad.

**El verdadero valor del clustering no está en descubrir grupos matemáticos, sino en comprender qué representan y cómo pueden contribuir a mejorar nuestras decisiones.**

---

# Conceptos clave

- **Clustering:** agrupamiento de observaciones similares.
- **Aprendizaje no supervisado:** aprendizaje sin etiquetas objetivo explícitas.
- **Cluster:** grupo de observaciones.
- **Centroide:** centro de un agrupamiento.
- **K-Means:** algoritmo basado en centroides.
- **DBSCAN:** agrupamiento basado en densidad.
- **HDBSCAN:** agrupamiento jerárquico basado en densidad.
- **Clustering jerárquico:** construcción de grupos organizados jerárquicamente.
- **Dendrograma:** representación visual de agrupamientos jerárquicos.
- **Gaussian Mixture Model:** modelo probabilístico de mezclas gaussianas.
- **Distancia euclidiana:** distancia geométrica entre puntos.
- **Escalado:** transformación de variables para controlar diferencias de escala.
- **StandardScaler:** estandarización mediante media y desviación estándar.
- **MinMaxScaler:** transformación a un intervalo definido.
- **Silhouette Score:** medida de cohesión y separación.
- **Davies-Bouldin Index:** medida de calidad relativa de agrupamientos.
- **Inercia:** suma de distancias cuadráticas a los centroides en K-Means.
- **PCA:** técnica de reducción de dimensionalidad.
- **Segmentación:** identificación de grupos con características compartidas.

---
