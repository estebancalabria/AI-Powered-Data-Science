# Seguimos con EDA

## Librerias de Python

* Librerias de Graficos
  * MatPlotLib
  * Seaborn
    * https://seaborn.pydata.org/

```
Graficame el boxplot que vimos pero con seaborn
```

* Libreria de Presentacion
  * Streamlit
    * https://streamlit.io/
    * Para presentar los graficos
    * Te hostea online una pagina web sin costo
      * https://share.streamlit.io/
    * El ejemplo que hicimos en clase
      * https://app-demo-cwimwyera5nvwspvbq8fa8.streamlit.app/
    * Otro Ejemplo
      * https://advanced-dashboard-demo.streamlit.app/
   
```
Creame para presentar un  dashboard con strelamlit que pueda presetnar online (dame la url) que muestre el histograma, el heatmap, las barras horizontales y uno de los de pie
```

## Correlaciones 

* Series Correlacionados -> Correlacion 1 (Fuertemente correlacionadas)
  * Serie 1 : 1, 2, 3, 4 ,5
  * Serie 2 : 2, 4, 6, 8, 10
* Series Algo correlacionadas
  * Serie 1 : 1, 2, 3, 4 ,5
  * Serie 2 : 2.5, 3.5, 6, 7.5, 9
  * Ejemplo : Peso y Altura
* Sere no correlacionadas
  * Serie 1 : 1, 2, 3, 4 ,5
  * Serie 2 : 1, -1, 1. -1. 1 

> [!NOTE]
> La correlacion se mide con valores entre -1 y 1


* Cuando dos variables estan fuerte correpacionadas
  * Podes predecir una en funcion de la otra
  * No es necesario usar las dos, a veces con una alcanza para un modelo de ML
 

## Matriz de Correlacion

* Muestra la correlacion entre distitnos pares de variables
* Se puede visualizar como una matriz numerica o como un heatmap
* Sirve como herramienta de decision

### Laboratorio

* Descargo el archivo de este repo Cliente_Bancario_EDa_Correlacion.xls desde el repo

* Lo adjunto en una nueva conversacion del agente analista

* Primero SIEMPRE le pido la explicacion para contextualizar el documento

```
Analiza el archivo, mira que columnas tiene, que significa cada una...
```

> Si esta indicacion la uso seguido la puedo guardar en la galeria de prompts para reutilizarla

* Elegimos columnas para hacer la matriz de correlacion

```
Elegime las columnas que seleccionarias del documento para generar una matriz de correlacion
```

> El clientID claramente no me aporta nada para la matriz de correlacion

* LA IA elige

```
Edad
IngresoMensual
SaldoPromedio
GastoTarjeta
AntiguedadCliente
CantidadProductos
TransaccionesMensuales
PorcentajeEndeudamiento
```

* Vamos a generar la matriz de Correlacion

```
Generame una matriz de correlacion utilizando esas variables y mostramela tanto en un heatmap donde se vea claramente el valor y las leyendas como asi tambien en una matriz numerica de texto. Tambien quiero el codigo en python para generar dicha matriz.
```

---
# Break
# Luego seguimos con ML
- https://kahoot.it/?pin=6950168&refer_method=link
---
