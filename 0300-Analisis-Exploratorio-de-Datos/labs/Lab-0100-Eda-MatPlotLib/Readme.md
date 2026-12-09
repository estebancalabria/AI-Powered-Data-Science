# Laboratorio: Análisis Exploratorio de Datos con Matplotlib y Agentes de IA

## Objetivo

Utilizar el Agente Analista de Microsoft 365 Copilot para realizar análisis exploratorio de datos (EDA) mediante visualizaciones generadas con Matplotlib.

Durante este laboratorio aprenderemos a:

- Identificar diferentes tipos de gráficos.
- Seleccionar visualizaciones según el objetivo del análisis.
- Utilizar Matplotlib mediante instrucciones en lenguaje natural.
- Interpretar distribuciones, tendencias, relaciones y valores atípicos.
- Analizar correlaciones entre variables.
- Inspeccionar el código Python generado por el agente.

## Herramientas

- Microsoft 365 Copilot.
- Agente Analista.
- Python.
- Matplotlib.

## Documentación

Matplotlib es una biblioteca de Python utilizada para crear visualizaciones de datos.

Documentación oficial:

https://matplotlib.org/

Galería de gráficos:

https://matplotlib.org/stable/plot_types/index.html

En este laboratorio utilizaremos la documentación de Matplotlib como referencia para solicitar al Agente Analista diferentes visualizaciones.

No es necesario escribir código Python manualmente.

---

# Ejercicio 1. Gráfico de barras

## Objetivo

Comparar cantidades entre diferentes categorías.

Los gráficos de barras permiten representar valores asociados a categorías discretas.

## Documentación

Ingresar a:

https://matplotlib.org/stable/plot_types/basic/bar.html

Observar el ejemplo de la función `bar()`.

## Actividad

Utilizaremos el dataset Titanic para comparar la cantidad de pasajeros por clase.

### Paso 1. Preparar los datos

Abrir el Agente Analista de Microsoft 365 Copilot.

Adjuntar el dataset Titanic que contiene la información de los pasajeros.

### Paso 2. Generar el gráfico

Copiar y pegar el siguiente prompt:

> Utilizá el dataset Titanic que adjunté.
>
> Generá un gráfico de barras utilizando específicamente la función `bar()` de Matplotlib.
>
> Quiero comparar la cantidad de pasajeros por clase.
>
> Incluí un título descriptivo y etiquetas para ambos ejes.
>
> Mostrá el código Python utilizado.
>
> Interpretá los resultados e identificá qué clase tiene la mayor cantidad de pasajeros.

### Paso 3. Analizar los resultados

Responder:

1. ¿Qué clase tiene más pasajeros?
2. ¿Qué diferencias observamos entre las clases?
3. ¿Por qué un gráfico de barras resulta apropiado para esta comparación?

---

# Ejercicio 2. Histograma

## Objetivo

Analizar la distribución de una variable numérica.

Los histogramas permiten observar cómo se distribuyen los valores de una variable mediante intervalos.

## Documentación

Ingresar a:

https://matplotlib.org/stable/plot_types/stats/hist.html
