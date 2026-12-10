# Antes de olvidarme

* https://www.metricsthatmatter.com/url/u.aspx?078064B42244464739

# Machine Learning

## Metricas

* Vamos a analizar un poco el tema de las metricas
  
* Vasmoa a utilizar el excel que tengo preparado en este repositorio Resultados_Modelo_Crediticio.xls
  
* Primero lo cargamos en el agente analista y generamos el contexto

```
En este excel tengo el resultado de las predicciones realizadas por un modelo de ML. Me gustaria que lo miraras, lo entendieras. TE voy a pedir luego indicaciones para analizae los resultados. No te apures.
```

* Siempre vamos a considerar estas metricas
    * Accuracy
    * Precision
    * Recall
    * F1-score
    * Matriz de confusión

> [!NOTE]
> Independientemente de que es cada metrica, me interesa saber que estan son las metricas que siempre se calculan y me ayudan a determinar si el modelo es adecuado o no para el objetivo de negocio que tenga.

* Le vamos a pedir al agente analista que me calcule las metricas

```
Utiliza el excel para calcularme estas metricas para poder responder cuestiones de negocio
  * Accuracy
    * Precision
    * Recall
    * F1-score
    * Matriz de confusión
```

* La resepuesta del agente analista

```
Mct Esteban Calabria, a partir de los 1.000 registros del archivo Resultados_Modelo_Crediticio.xlsx, estos son los resultados calculados.

Asumimos que:

0: el cliente paga su crédito.
1: el cliente incumple el pago (clase positiva).
1. Métricas del modelo
Métrica	Resultado	Pregunta de negocio
Accuracy	93,00 %	¿Qué porcentaje de predicciones fueron correctas?
Precision	42,86 %	De los clientes identificados como riesgosos, ¿cuántos realmente incumplieron?
Recall	50,00 %	De los clientes que realmente incumplieron, ¿cuántos detectamos?
F1-score	46,15 %	¿Qué tan equilibrado es el modelo entre detectar incumplimientos y evitar falsas alarmas?

Resultados calculados directamente del Excel.

2. Matriz de confusión
Resultado real / Predicción	Paga (0)	No paga (1)
Paga (0)	900 (TN)	40 (FP)
No paga (1)	30 (FN)	30 (TP)

Interpretación:

900 verdaderos negativos (TN): clientes que pagaron y fueron correctamente identificados.
30 verdaderos positivos (TP): clientes que incumplieron y fueron correctamente detectados.
40 falsos positivos (FP): clientes que habrían pagado, pero fueron clasificados como riesgosos.
30 falsos negativos (FN): clientes que incumplieron, pero el modelo consideró buenos pagadores.
3. Análisis de negocio
Accuracy: 93 %

El modelo acierta en 930 de las 1.000 predicciones.

Sin embargo, 940 clientes realmente pagaron sus créditos.

Un modelo que predijera que todos van a pagar obtendría un Accuracy del 94 %.

Por lo tanto, el 93 % puede resultar engañoso.

Precision: 42,86 %

Cuando el modelo identifica un cliente como riesgoso, solamente acierta en el 42,86 % de los casos.

Problema de negocio: el banco podría rechazar créditos a clientes que realmente habrían pagado.

Recall: 50 %

El modelo identifica solamente a la mitad de los clientes que terminaron incumpliendo.

Problema de negocio: el banco podría otorgar créditos a clientes que posteriormente no pagarían.

F1-score: 46,15 %

El modelo presenta un equilibrio limitado entre Precision y Recall.

Esto confirma que un Accuracy elevado no garantiza una buena capacidad para detectar incumplimientos.

4. Conclusión

El modelo tiene un Accuracy del 93 %, pero solamente detecta el 50 % de los incumplimientos.

Desde la perspectiva bancaria, esto plantea dos riesgos:

Riesgo financiero: otorgar créditos a clientes que terminarán incumpliendo.
Riesgo comercial: rechazar clientes que habrían cumplido sus obligaciones.
Pregunta clave para el negocio

¿Qué resulta más costoso para el banco: aprobar un crédito que no se pagará o rechazar un crédito que sí se habría pagado?

La respuesta determinará si debemos priorizar Precision, Recall o una combinación de ambas métricas.

Mi recomendación: no utilizar este modelo como único criterio de aprobación crediticia sin evaluar primero los costos de ambos tipos de error.
```

* Preguntas del negocio

```
Si fuera muy riesgoso para mi negocio que haya clientes que no paguen y no lo pueda detectectar. Crees que mi modelo es efectivo?
```

> Aca claramente no es efectivo el modelo

* Otra pregunta de negocio

```
Si para mi lo verdaderamennte importante fuera que el modelo acierte si paga o no independientemente de la tasa de morososo. En ese caso el modelo es efectivo?. Independiente de lo otro. Si o no
```

* Conclusion
  * La efectividad del modelo no depende de una sola metrica. Hay verlas a todas
  * Lo importante una vez que tengo las metricas son las preguntas que yo le hago para el modelo de IA


## Modelo Clasificacion

* Voy a utilizar el archivo Riesgo_Crediticio

* Voy a iniciar una sesion nueva del agente Analista

* Analizamos el dataset

```
Analizar y describir el Dataset.
```

> [!NOTE]
> Vamos a suponer que este documento contiene solamente los datos de entreamiento. Los datos de prueba los tengo en otro archivo

* Seleccionar Features y Labes

```
Separame las columnas objetivo, labes, los que voy a usar para predecir (features) y que columnas no voy a utilizar en el entrenamiento.
```

* Elegir un modelo para entrenar

```
A partir de los datos quiero que me sugieras un modelo para entrenar. Todos los datos provistos cooresponden a datos de entrenamiento que ya han pasado por un proceso de limpieza de datos
```

```
Si quisiera que el modelo me pueda explicar la decision que voy a tomar tambien usarias ese modelo?
```

* Entrenar un Radom Forrest.

```
Quiero que entrenes un modelo de perdiccion random forrest para predecil el incumplimiento. Quiero que me guardes el modelo para que yo lo pueda descargar y utilizar para hacer predicciones. Utiliza Sckit-learn y quiero tambien el codigo en python que utlizaste para entrenar el modelo ademas del archivo del modelo. 
```

> [!NOTE]
> Lo correcto seria seguir iterando con preguntas del negocio como hicimos antes

* Voy a tratar de usar el agente Analista para con el modelo entrenado hacer una prediccion
  * Creo una nueva sesion en una solapa nueva del agente analista

```
Con el archivo del modelo. Como utilizo para hacer una prediccion sin tener que volver a entrenar el modelo.
```

## Modelo Clustering (Aprendizaje no supervisado)

* Usamos el Excel Clientes_Bancarios_Clustering.xls

* Abrir una nueva sesion del agente analista

* Analizamos y contextualizamos los datos

```
Analizá el archivo Excel adjunto.

Contiene información sobre 1.000 clientes bancarios.

Realizá una exploración inicial:

Identificá las columnas disponibles.
Mostrá la cantidad de registros.
Identificá los tipos de datos.
Detectá valores faltantes.
Calculá estadísticas descriptivas de las variables numéricas.
Identificá posibles valores extremos.
Explicá brevemente qué información contiene el dataset.

No ejecutes algoritmos de Machine Learning todavía.
```

* Ejecutar el clustering con K-MEans (me adelanto la limpieza y el EDA)

```
Utilizando las características estandarizadas anteriormente, ejecutá el algoritmo K-Means.

Utilizá Scikit-learn si está disponible.

Configurá:

n_clusters=3.
random_state=42.
n_init=10.
Entrená el modelo y asigná un cluster a cada cliente.

Mostrá:

La cantidad total de clusters.
La cantidad de clientes asignados a cada cluster.
El porcentaje de clientes correspondiente a cada grupo.
Una tabla con algunos clientes y su cluster asignado.
Conservá el modelo y las asignaciones para analizarlos posteriormente.

No interpretes todavía los perfiles comerciales de los grupos.
```

* Una vez que tenemos el clustering podemos continuar con la interpretacion y las preguntas de negocios

```
Interpretame los resultados y dales un nombre a cada cluster de acuerdo a las caractersiticas princpales de los clientes que lo componen
...
```
