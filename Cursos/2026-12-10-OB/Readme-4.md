# Machine Learning

* Ahora estanos en la era de la IA generativa -> Pero los algotimos de MAchine Learning existen ya hace tiempo, solo que ahora se les empezo a prestar mas atencion
* La ia generativa de hoy se basa principalmente en redes neuronales (deep learning), Los algoritmos de ML son mas algoritmos estadisticos
* Hoy en dia los algoritmos ya estan programados en librerias de python (scikit-learn) y no es necesario saberlos programar, solo saber el nombre
* IA Generativa -> Hacer algo nuevo que no existia, ML -> Hacer predicciones

## Casos de Uso de ML Supervisado

* Vamos a ver los distintos casos de uso, cada uno tiene sus propio algotitmos

* Casos de Uso
    * Clasificacion
      * Arboles de decision
          * Se pueden explicar
      * Random Forrest
      * KNN (Vecinos mas cercanos)
    * Regresion
      * Regresion Lineal
      * Random Forrest Regressor
    * Deteccion de anomalias
      * Isolation Forrest

## Casos de USO ML No Supervisado

* Clustering
  * KMeans

## Funcionamiento

* Columnas de una tabla
    * Vamos a elegir una columna que queremos predecir (Label / Categoria)
        * Si queremos predecir una categoria discreta -> Clasificacion
            * Ejemplo : Predecir si nos va a comprar o n
        * Si queremos predecir un valor continuo -> Regresion
            * Ejemplo : Predecir el valor de la inflacion
    * Vamos a elegir las columnas que usamos para predecir ( Features)
        * Entra el juego el criterio del analista de datos
    * Hay variables que ya a simple vista no las a vamos a utilizar

* Ejercicio del titanic
   * ClientID
   * Name
   * Sex
   * Age
   * Costo_Pasaje
   * Survived (Se salva o no)

* Que le puedo preguntar a estos, que me va a interesar poder predecir con estos datos (labels)
   * Voy a querer predecir la columna Survived si se salva o no
 
* Que datos no me interesan para hacer la prediccion
   * ClientID, Name
 
* Que columnas voy a usar para poder predecir si se salva o no (features)
   * Sex, Age, Costo Pasaje

> [!NOTE]
> Que tan verdadera esa frase del titatic donde para llenar los botes salvavidas decia "Las mujeres y los ninios primero!"

## Recurso para aprender ML

* Kaggle
  * https://www.kaggle.com/

## PRoceso de ML para aprendiza supervisado

* Obtener los datos
  * No hay qeu subestimarlo
  * A veces hay que integrar datos de distintas fuentes
  * Lleva su tiempo
    
*  Limpieza de los datos
   *  Los datos que recolectamos asi como estan casi nunca se pueden usar
   *  Hay que ordenarlo
      * Todas las columnas (como las fechas) en un formato consistente
      * Ver que hacemos con los valores faltantes (los modelos de ML no se llevan bien con los valores faltantes)
      * Normalizar los datos
   * El trabajo mas laborioso y es una realidad que es una de las tareas principales

* Elegir features y labels
   * Elegir que columna vamos a predecir
   * Elegir que columnas camos a unsar para predecir 

* Separacion entre datos de prueba y datos de entreanmiento

* Entrena el modelo con los datos de Entrenamiento
   * Elegimos uno o varios modelo de ML
   * Puede ser que entrenemos varios modelos de ML para ver cual se comporta mejor

* Verificar el modelo con los datos de prueba
   * Sacamos una serie de metricas para evaluar el modelo
      * Accuracy
      * Confusion Matrix
      * ...
    
* Evaluamos que modelo usamos
   * Ejemplo tengo un modelo con una accuracy del 95% pero el 5% de las veces que falla pierdo plata
   * Otro modelo con una accuracy del 60% donde muchas veces encuentra falsos positivos pero no deja pasar ninguno de ese 5% donde perdia plata
 
* Para elegir el modelo tenemos que entender el problema del negocio y ver que me conviene en cada caso

* Ahora vamos a suponer que hicimos todo el proce de ML y tenemos un modelo
*  Con ese modelo los usamos con los datos de prueba y vamos a evaluar las metricas del modelo
*  Caso, Dio, Deberia Dat

---
# Break
Luego evaluas los de las metricas
---



  
