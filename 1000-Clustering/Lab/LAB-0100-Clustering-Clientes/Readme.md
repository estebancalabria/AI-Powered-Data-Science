# Laboratorio: Segmentación de Clientes Bancarios mediante Clustering

## Objetivos

En este laboratorio utilizaremos el agente **Analyst de Microsoft 365 Copilot** para descubrir grupos de clientes bancarios mediante técnicas de aprendizaje no supervisado.

Al finalizar, podremos:

- Comprender cómo funciona el clustering.
- Identificar variables relevantes para segmentar clientes.
- Aplicar el algoritmo K-Means.
- Comprender la importancia del escalado de variables.
- Comparar diferentes cantidades de clusters.
- Evaluar agrupamientos mediante Silhouette Score.
- Visualizar e interpretar los segmentos identificados.
- Comprender cómo los resultados pueden contribuir al conocimiento del negocio.

**Duración estimada:** 25-30 minutos.

---

# Escenario

Una institución financiera quiere comprender mejor los diferentes comportamientos de sus clientes.

El banco dispone de información sobre ingresos, saldos, productos contratados y utilización de servicios.

Sin embargo, no conoce previamente cuántos grupos de clientes existen ni qué características los diferencian.

El equipo de ciencia de datos quiere investigar si es posible identificar segmentos mediante Machine Learning.

Nuestro objetivo será utilizar **K-Means**, un algoritmo de aprendizaje no supervisado, para descubrir grupos de clientes con características similares.

A diferencia de los ejercicios de clasificación, **no tenemos una variable objetivo ni categorías conocidas previamente**.

El algoritmo deberá identificar los agrupamientos a partir de los datos.

---

# Dataset

**Archivo:** `Clientes_Bancarios_Clustering.xlsx`

El archivo contiene 1.000 registros sintéticos de clientes bancarios.

| Variable | Descripción |
|---|---|
| `ID_Cliente` | Identificador único del cliente. |
| `Edad` | Edad del cliente. |
| `IngresoMensual` | Ingreso mensual declarado. |
| `SaldoPromedio` | Saldo promedio de sus cuentas. |
| `ProductosContratados` | Cantidad de productos financieros contratados. |
| `TransaccionesMensuales` | Cantidad de operaciones mensuales. |
| `OperacionesDigitales` | Cantidad de operaciones realizadas mediante canales digitales. |
| `AntiguedadCliente` | Años de antigüedad como cliente. |

El dataset no contiene ninguna columna que indique el segmento al que pertenece cada cliente.

**Los grupos deberán descubrirse mediante el algoritmo de clustering.**

Todos los datos son ficticios y se utilizan exclusivamente con fines educativos.

---

# Paso 1. Explorar los datos

1. Abrí Microsoft 365 Copilot.
2. Seleccioná el agente **Analyst**.
3. Adjuntá el archivo `Clientes_Bancarios_Clustering.xlsx`.
4. Utilizá el siguiente prompt.

### Prompt 1: Exploración inicial

> Analizá el archivo Excel adjunto.
>
> Contiene información sobre 1.000 clientes bancarios.
>
> Realizá una exploración inicial:
>
> 1. Identificá las columnas disponibles.
> 2. Mostrá la cantidad de registros.
> 3. Identificá los tipos de datos.
> 4. Detectá valores faltantes.
> 5. Calculá estadísticas descriptivas de las variables numéricas.
> 6. Identificá posibles valores extremos.
>
> Explicá brevemente qué información contiene el dataset.
>
> No ejecutes algoritmos de Machine Learning todavía.

### Análisis

Observá los resultados:

- ¿Qué características tenemos de los clientes?
- ¿Qué variables presentan mayor variabilidad?
- ¿Existen diferencias importantes de escala?
- ¿Qué información podría resultar útil para identificar grupos?

---

# Paso 2. Seleccionar y preparar las variables

Antes de aplicar clustering, necesitamos seleccionar las características que utilizaremos para comparar clientes.

En este caso, no tenemos una variable objetivo.

### Prompt 2: Selección y preparación

> Queremos identificar grupos de clientes con comportamientos financieros similares mediante K-Means.
>
> Prepará los datos para clustering.
>
> Realizá las siguientes tareas:
>
> 1. Excluí ID_Cliente de las variables utilizadas para calcular similitudes.
> 2. Utilizá las demás variables numéricas como características del agrupamiento.
> 3. Verificá que no existan valores faltantes o inconsistencias.
> 4. Aplicá StandardScaler para estandarizar las características.
> 5. Explicá por qué el escalado es importante para K-Means.
>
> Conservá los identificadores de clientes para relacionar posteriormente los resultados con los registros originales.
>
> No ejecutes K-Means todavía.

### Análisis

Considerá:

- ¿Por qué no debemos utilizar ID_Cliente?
- ¿Qué sucedería si no estandarizáramos las variables?
- ¿Por qué el saldo promedio podría dominar el cálculo de distancias?
- ¿Cómo influye la selección de variables en los grupos que descubriremos?

**Importante:** el clustering depende de las características utilizadas para definir la similitud entre observaciones.

---

# Paso 3. Ejecutar K-Means con tres clusters

Comenzaremos utilizando **K-Means con K=3**.

Esto significa que solicitaremos al algoritmo identificar tres grupos.

### Prompt 3: K-Means con K=3

> Utilizando las características estandarizadas anteriormente, ejecutá el algoritmo K-Means.
>
> Utilizá Scikit-learn si está disponible.
>
> Configurá:
>
> - n_clusters=3.
> - random_state=42.
> - n_init=10.
>
> Entrená el modelo y asigná un cluster a cada cliente.
>
> Mostrá:
>
> 1. La cantidad total de clusters.
> 2. La cantidad de clientes asignados a cada cluster.
> 3. El porcentaje de clientes correspondiente a cada grupo.
> 4. Una tabla con algunos clientes y su cluster asignado.
>
> Conservá el modelo y las asignaciones para analizarlos posteriormente.
>
> No interpretes todavía los perfiles comerciales de los grupos.

### Análisis

- ¿Cuántos clientes quedaron en cada grupo?
- ¿Los clusters tienen tamaños similares?
- ¿Todos los clientes fueron asignados a un grupo?
- ¿Qué significa el número asignado a cada cluster?

Recordá que los identificadores de clusters son arbitrarios.

**Cluster 0 no representa necesariamente un grupo mejor o peor que Cluster 1.**

---

# Paso 4. Visualizar los clusters

Ahora vamos a representar gráficamente los grupos identificados.

### Prompt 4: Visualización

> Utilizando los resultados de K-Means con K=3, generá un diagrama de dispersión.
>
> Configurá:
>
> - Eje X: SaldoPromedio.
> - Eje Y: TransaccionesMensuales.
> - Color: cluster asignado.
>
> Utilizá los valores originales de las variables para representar los ejes.
>
> Incluí:
>
> - Título.
> - Etiquetas de ejes.
> - Leyenda de clusters.
>
> Explicá qué diferencias visuales observás entre los grupos.
>
> Aclarame si existe superposición entre clusters.

### Análisis

Observá el gráfico:

- ¿Los grupos aparecen claramente separados?
- ¿Existen clientes con características similares asignados a clusters diferentes?
- ¿Qué diferencias observamos en saldos y transacciones?
- ¿Podemos comprender completamente los clusters utilizando solamente estas dos variables?

**Importante:** K-Means utilizó múltiples características, pero el gráfico muestra solamente dos dimensiones.

Por eso, los grupos pueden superponerse visualmente aunque el algoritmo haya identificado diferencias considerando todas las variables.

---

# Paso 5. Calcular Silhouette Score

Ahora evaluaremos la calidad del agrupamiento.

El **Silhouette Score** permite analizar la cohesión y separación de los clusters.

Sus valores se encuentran entre -1 y +1.

En términos generales:

- Valores cercanos a +1 indican agrupamientos relativamente bien definidos.
- Valores cercanos a 0 indican observaciones próximas a fronteras entre grupos.
- Valores negativos pueden indicar asignaciones poco apropiadas.

### Prompt 5: Silhouette Score

> Calculá el Silhouette Score correspondiente al modelo K-Means con K=3.
>
> Utilizá las características estandarizadas y las asignaciones de clusters obtenidas anteriormente.
>
> Mostrá:
>
> 1. El valor calculado.
> 2. Qué mide Silhouette Score.
> 3. Cómo debemos interpretar el resultado.
> 4. Qué limitaciones tiene esta métrica.
>
> No modifiques los clusters ni vuelvas a entrenar el modelo.

### Análisis

- ¿Qué valor obtuvimos?
- ¿Los grupos parecen estar bien diferenciados?
- ¿Podemos afirmar que los clusters son útiles para el negocio solamente por esta métrica?

---

# Paso 6. Comparar diferentes cantidades de clusters

Hasta ahora utilizamos K=3.

Pero no sabemos si tres grupos representan la mejor estructura posible.

Vamos a comparar diferentes configuraciones.

### Prompt 6: Comparación de K

> Utilizando exactamente las mismas características estandarizadas, ejecutá K-Means con:
>
> - K=3.
> - K=4.
> - K=5.
>
> Utilizá:
>
> - random_state=42.
> - n_init=10.
>
> Para cada configuración calculá:
>
> 1. Silhouette Score.
> 2. Inercia.
> 3. Cantidad de clientes por cluster.
>
> Presentá una tabla comparativa.
>
> Explicá qué configuración obtiene el mejor Silhouette Score.
>
> No modifiques las características ni el procedimiento de escalado.

### Análisis

Compará los resultados:

- ¿Qué valor de K obtuvo el mayor Silhouette Score?
- ¿Cómo cambia la inercia cuando aumenta K?
- ¿Los clusters se vuelven más pequeños?
- ¿Existe alguna configuración que produzca grupos muy desbalanceados?

**Un mayor número de clusters no significa necesariamente una mejor segmentación.**

---

# Paso 7. Interpretar los perfiles de clientes

Ahora vamos a investigar qué caracteriza a los grupos identificados.

Utilizaremos la configuración con mejor Silhouette Score entre K=3, K=4 y K=5.

### Prompt 7: Perfil de clusters

> Seleccioná la configuración de K-Means que obtuvo el mejor Silhouette Score entre K=3, K=4 y K=5.
>
> Utilizando las asignaciones de esa configuración, analizá las características de cada cluster.
>
> Calculá para cada grupo:
>
> - Cantidad de clientes.
> - Edad promedio.
> - Ingreso mensual promedio.
> - Saldo promedio.
> - Cantidad promedio de productos contratados.
> - Transacciones mensuales promedio.
> - Operaciones digitales promedio.
> - Antigüedad promedio.
>
> Presentá los resultados en una tabla comparativa.
>
> Utilizá los valores originales de las variables, no los valores estandarizados.
>
> Explicá qué características diferencian a los grupos.

### Análisis

- ¿Qué grupo presenta mayores saldos?
- ¿Qué grupo realiza más operaciones?
- ¿Qué grupo utiliza más los canales digitales?
- ¿Existen diferencias en la cantidad de productos?
- ¿Podemos identificar comportamientos claramente diferenciados?

---

# Paso 8. Generar un heatmap de perfiles

Para comparar los clusters visualmente, utilizaremos un mapa de calor.

### Prompt 8: Heatmap de clusters

> Generá un heatmap que permita comparar los perfiles de los clusters seleccionados.
>
> Utilizá:
>
> - Filas: clusters.
> - Columnas: características numéricas.
> - Valores: promedio estandarizado de cada característica dentro de cada cluster.
>
> Incluí una escala de colores centrada en cero.
>
> Explicá:
>
> 1. Qué variables presentan valores relativamente altos en cada grupo.
> 2. Qué variables presentan valores relativamente bajos.
> 3. Cuáles son las principales diferencias entre clusters.
>
> Aclarame que los valores estandarizados permiten comparar perfiles, pero no representan las unidades originales de las variables.

### Análisis

El heatmap permite identificar rápidamente qué características distinguen a cada grupo.

Por ejemplo, podríamos encontrar:

- Un grupo con saldos elevados.
- Un grupo con alta actividad digital.
- Un grupo con pocos productos y baja actividad.

Los perfiles concretos dependerán de los resultados obtenidos.

---

# Paso 9. Interpretar los segmentos desde el negocio

Hasta ahora identificamos grupos matemáticos.

Ahora necesitamos investigar qué podrían representar para la institución financiera.

### Prompt 9: Interpretación de negocio

> Actuá como un especialista en ciencia de datos que debe presentar los resultados de clustering a responsables de una institución financiera.
>
> Utilizando los perfiles obtenidos:
>
> 1. Proponé un nombre descriptivo para cada cluster.
> 2. Explicá qué características distinguen a cada grupo.
> 3. Identificá posibles preguntas de negocio que podrían investigarse a partir de estos segmentos.
> 4. Explicá qué información adicional necesitaríamos para validar su utilidad.
> 5. Identificá las limitaciones del análisis.
>
> Basá las interpretaciones exclusivamente en las características observadas.
>
> No asumas que los clusters representan categorías comerciales previamente definidas.
>
> No propongas decisiones automáticas sobre clientes basadas solamente en estos agrupamientos.

### Reflexión

Un algoritmo puede identificar grupos estadísticamente diferenciados.

Pero eso no significa automáticamente que esos grupos sean útiles para el negocio.

Necesitamos comprender:

- Qué representan.
- Si son estables.
- Si las diferencias son relevantes.
- Qué decisiones podrían mejorar.
- Qué consecuencias tendría utilizarlos.

**El algoritmo descubre agrupamientos; el conocimiento del negocio permite interpretar su significado.**

---

# Paso 10. Examinar el código Python

Cuando Analyst permite acceder al código utilizado, podemos estudiar cómo se realizó el análisis.

### Prompt 10: Código y reproducibilidad

> Mostrá el código Python utilizado para:
>
> 1. Seleccionar las características.
> 2. Aplicar StandardScaler.
> 3. Ejecutar K-Means.
> 4. Calcular Silhouette Score.
> 5. Comparar K=3, K=4 y K=5.
> 6. Generar las visualizaciones.
> 7. Calcular los perfiles de cada cluster.
>
> Identificá las bibliotecas utilizadas.
>
> Explicá brevemente las principales funciones.
>
> Diferenciá el código efectivamente ejecutado de cualquier código adicional que propongas como ejemplo.
>
> Explicá cómo podríamos conservar y reutilizar este análisis en otro entorno Python.

Si el código está disponible, podés conservarlo para estudiarlo y reutilizarlo posteriormente.

---

# Reflexión final

Durante este laboratorio utilizamos K-Means para descubrir grupos de clientes bancarios.

A diferencia de la clasificación supervisada, no disponíamos de etiquetas que indicaran previamente a qué grupo pertenecía cada cliente.

El algoritmo identificó agrupamientos utilizando las características seleccionadas.

Posteriormente:

- Visualizamos los grupos.
- Calculamos Silhouette Score.
- Comparamos diferentes valores de K.
- Investigamos las características de cada cluster.
- Interpretamos los resultados desde el negocio.

Esto permite comprender que **el clustering no predice categorías conocidas, sino que descubre estructuras en los datos**.

Sin embargo, los resultados dependen de las variables seleccionadas, del escalado y de los parámetros del algoritmo.

---

# Conclusiones

En este laboratorio utilizamos Analyst para aplicar técnicas de aprendizaje no supervisado.

Trabajamos con:

- K-Means.
- StandardScaler.
- Silhouette Score.
- Inercia.
- Diagramas de dispersión.
- Heatmaps.
- Análisis de perfiles.

Comprobamos que diferentes cantidades de clusters pueden producir resultados distintos.

También aprendimos que una buena métrica estadística no garantiza que los segmentos tengan utilidad comercial.

La inteligencia artificial puede ayudarnos a ejecutar algoritmos, visualizar resultados e interpretar agrupamientos.

Pero seguimos siendo responsables de validar las conclusiones y comprender su significado.

**El objetivo del clustering no es simplemente dividir clientes en grupos, sino descubrir patrones que permitan comprender mejor sus comportamientos y formular nuevas preguntas de negocio.**
