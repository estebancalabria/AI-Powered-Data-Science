# Laboratorio: Matriz de correlación de clientes bancarios

## Objetivo

Utilizar el agente Analyst de Microsoft 365 Copilot para identificar y visualizar correlaciones entre variables de clientes bancarios.

## Escenario

Una entidad bancaria quiere comprender qué relaciones existen entre las características y los comportamientos de sus clientes.

Para ello, analizaremos un dataset de 500 clientes que contiene información sobre ingresos, saldos, gastos, antigüedad, productos contratados y endeudamiento.

No buscamos realizar predicciones, sino descubrir relaciones entre variables.

## Paso 1. Cargar los datos

1. Abrir Microsoft 365 Copilot.
2. Seleccionar el agente **Analyst**.
3. Adjuntar el archivo `Clientes_Bancarios_EDA.xlsx`.

## Paso 2. Generar la matriz de correlación

**Prompt:**

> Calculá la matriz de correlación de Pearson entre todas las variables numéricas del dataset.
>
> Excluí el identificador del cliente.
>
> Mostrá los coeficientes de correlación redondeados a dos decimales.

## Paso 3. Visualizar las correlaciones

**Prompt:**

> Representá la matriz de correlación mediante un heatmap utilizando Python y Matplotlib.
>
> Mostrá los coeficientes dentro de cada celda.
>
> Utilizá una escala de colores que permita distinguir correlaciones positivas, negativas y cercanas a cero.

## Paso 4. Identificar relaciones

**Prompt:**

> Analizá la matriz de correlación e identificá:
>
> 1. Las cinco correlaciones positivas más fuertes.
> 2. Las correlaciones negativas más importantes.
> 3. Las variables que prácticamente no presentan correlación lineal.
>
> Explicá cada relación desde una perspectiva de negocio bancario.
>
> No incluyas las correlaciones de una variable consigo misma.

## Paso 5. Interpretar los resultados

Recordemos:

- **+1:** correlación positiva perfecta.
- **-1:** correlación negativa perfecta.
- **0:** ausencia de correlación lineal.
- Cuanto más cerca de +1 o -1, mayor es la fuerza de la correlación lineal.
- Correlación no implica causalidad.

## Resultado esperado

Al finalizar, los participantes habrán:

1. Generado una matriz de correlación de Pearson.
2. Visualizado las relaciones mediante un heatmap.
3. Identificado correlaciones positivas, negativas y cercanas a cero.
4. Interpretado las relaciones desde una perspectiva bancaria.
5. Comprendido que correlación no implica causalidad.

**Herramientas:** Microsoft 365 Copilot, Analyst, Python y Matplotlib.
