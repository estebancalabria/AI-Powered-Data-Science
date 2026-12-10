# Ciencia de Datos Potenciada con IA

# Programa

* Intro
* Cambio de paradigma de la Ciencia de Datos en la epoca de IA
* Agentes Preconstruidos de IA
* EDA (Analisis exploratorio de Datos)
* Machine Learning
  * Aprendizaje supervisado
    * Clasificacion
    * Regresion (Predecir Valores Futuros)
    * Deteccion de Anomalias
  * Aprendizaje no Supervisado
    * Clustering
  * Limpieza y Calidad de los Datos
    * Recopilacion de los datos
* Toma de Decisiones
* Definir un proceso reproducible para Ciencia de Datos
  * Galeria de Prompts
  * Skills.
  * Crear sus propios agentes

---

# Agente de Copilot para Ciencia de Datos

* Agente Analista
* Agente Investigador
* Prompt Coach
* ...Nuevo Agente / Cuadernos

> Tambien vamos a usar Excel como Fuente de Datos

# Metodologia

* Tips
 * Usar parte de los datos con el Agente Analista
 * Extraer el algoritmo
 * Ejecutarlo localmente con todos los datos

* Otros Tips
 * Cada prompt pasarlo por el agente prompt coach

* Siempre empezar pidiendole a la IA que entienda y contextualice todo 

# Agente Analista

* El Chat comun de copilot no es adecuado para el analisis de datos
* Si le pasas un excel muy extenso nada me asegura que lo procese todo y los valoes que me muestre sea correcto
* Vamos a comenzar armando un set de datos
 * https://excel.cloud.microsoft/
* Columnas
  * Cliente
  * Sucursal
  * Producto
  * Monto
  * Estado

* Primero le convertimos las columnas en una tabla
 * En la practica funciona mejor de esta manera

```
Convertime las columnas en una tabla
```

* LLenar con datos de prueba

```
Generame 2000 datos de prueba, completame la tabla tblClientes con datos posibles de una entidad banaria. El producto es por ejemplo Cuenta Corriente, etc... LA sucursal que sean sucursales de Puerto Rico.. El estado es el estado de la transacciion.
```

* Si este prompt lo mejoro con el prompt coach me devuelve algo asi

```
Generá **2.000 registros de datos sintéticos** para simular las operaciones de una entidad bancaria de Puerto Rico.

Completá directamente la tabla existente **tblClientes** del archivo Excel, respetando exactamente los nombres de las columnas y sus tipos de datos.

### Requisitos

1. **Cantidad:** Generá 2.000 registros diferentes y realistas.
2. **Productos bancarios:** Utilizá productos habituales de una entidad financiera, como:
   - Cuenta Corriente
   - Cuenta de Ahorros
   - Tarjeta de Crédito
   - Préstamo Personal
   - Préstamo Hipotecario
   - Préstamo de Auto
   - Certificado de Depósito

3. **Sucursales:** Utilizá ubicaciones de Puerto Rico, como San Juan, Bayamón, Carolina, Ponce, Caguas, Mayagüez, Arecibo y Guaynabo.

4. **Estado:** Este campo representa el estado de la transacción bancaria, no el estado del cliente. Utilizá valores como:
   - Completada
   - Pendiente
   - Rechazada
   - Cancelada

5. **Realismo de los datos:**
   - Generá importes coherentes con cada producto bancario.
   - Utilizá fechas distribuidas a lo largo de los últimos 12 meses, cuando corresponda.
   - Mantené relaciones lógicas entre los campos.
   - Introducí variedad en los registros para permitir análisis estadísticos.
   - Evitá patrones excesivamente repetitivos.
   - Utilizá exclusivamente datos ficticios, sin información personal real.

### Instrucciones importantes

- Trabajá sobre la tabla **tblClientes** existente.
- No modifiques los nombres ni la estructura de las columnas.
- No agregues columnas nuevas.
- No reemplaces fórmulas existentes.
- No crees una tabla adicional.
- Completá todos los campos obligatorios.
- Verificá que los datos sean consistentes y que la tabla contenga exactamente 2.000 registros de prueba al finalizar.

**Resultado esperado:** La tabla tblClientes debe quedar completa con 2.000 registros bancarios sintéticos, variados y coherentes, listos para realizar análisis con Excel y Microsoft 365 Copilot.
```

## Limitaciones del copilot comin

> [!WARN]
> NO HACER NUNCA EN EL COPILOT COMUN ALGO COMO ESTO

```
Calculame el monto total por surcusal. 
```

> [!WARN]
> NO PUEDO ASEGURAR QUE EL COPILOT COMUN USE EL INTERPRETE DE CODIGO Y QUE LOS RESULTADOS SEAN FIABLES

## Agente analista

* Primero  siempre vamps a hacer un analisis prelimar aunque nosotros entendamos bien los datos
* Esto le da contexto a la IA para entender de que trata todo
* Identificar supuestos incorrectos de la IA

* Prompt mejorado con Prompt Coach
```
Actuá como un analista de datos especializado en análisis exploratorio de datos (EDA).

Analizá el archivo Excel adjunto para comprender su estructura, contenido y potencial analítico.

**Importante:** Esta es una etapa inicial de exploración. No modifiques, elimines ni agregues datos al archivo original.

### 1. Exploración de la estructura
- Identificá las hojas y tablas disponibles.
- Indicá la cantidad de registros y columnas de cada tabla.
- Identificá los nombres de las columnas y sus tipos de datos.
- Explicá qué representa cada columna desde una perspectiva de negocio.
- Identificá posibles relaciones entre las columnas.

### 2. Evaluación de la calidad de los datos
- Identificá valores nulos, vacíos o faltantes.
- Detectá posibles registros duplicados.
- Señalá inconsistencias en los formatos o tipos de datos.
- Identificá valores atípicos o potencialmente incorrectos.
- Diferenciá los problemas confirmados de las posibles anomalías que requieren revisión.

### 3. Comprensión del negocio
- Explicá qué tipo de información contiene el archivo.
- Identificá las principales entidades y variables.
- Describí qué procesos de negocio podrían estar representados.
- Señalá posibles limitaciones de los datos disponibles.

### 4. Oportunidades de análisis
Proponé diferentes análisis que podrían realizarse utilizando exclusivamente la información disponible.

Para cada análisis, indicá:
- **Nombre del análisis.**
- **Pregunta de negocio:** ¿Qué queremos descubrir?
- **Columnas necesarias:** ¿Qué variables utilizaríamos?
- **Técnica recomendada:** Estadísticas descriptivas, agrupaciones, correlaciones, tendencias temporales, segmentación, etc.
- **Visualización sugerida:** Gráfico de barras, líneas, dispersión, mapa de calor, etc.
- **Valor de negocio:** ¿Qué decisiones podría ayudar a tomar?

Priorizá los análisis según su utilidad y viabilidad con los datos disponibles.

### 5. Presentación de resultados
Organizá tu respuesta en las siguientes secciones:

1. Resumen general del archivo.
2. Diccionario de datos en formato de tabla.
3. Evaluación de calidad de los datos.
4. Interpretación del contexto de negocio.
5. Propuestas de análisis, ordenadas por prioridad.
6. Recomendaciones para continuar.

### Restricciones
- No modifiques el archivo original.
- No generes ni agregues registros.
- No inventes información que no esté presente.
- Diferenciá claramente los hechos observados de las interpretaciones o hipótesis.
- Si no podés verificar algún aspecto, indicalo explícitamente.
- No realices todavía los análisis propuestos. Limitate a identificar y explicar las oportunidades.

**Objetivo final:** Obtener una comprensión clara del dataset, evaluar su calidad e identificar qué preguntas de negocio podemos responder antes de comenzar el análisis.
```

* Ahora si ya con el contexto donde entendemos el archivo puedo empezar a hacer preguntas

```
Quiero saber el monto total de todas las operaciones. Y tambien el monto total de todas las operaciones por sucursal.
```

* Trazabilidad y reproducibilidad

```
Mostrae el codigo en python que puedo usar para hacer ese calculo
```

* Me genera este codigo

```python
import pandas as pd

# 1. Cargar el archivo Excel
df = pd.read_excel("OB-OperacionesBancarias.xlsx")

# 2. Calcular el monto total de todas las operaciones
monto_total = df["Monto"].sum()

print(f"Monto total de operaciones: ${monto_total:,.2f}")

# 3. Calcular el monto total por sucursal
montos_por_sucursal = (
    df.groupby("Sucursal")["Monto"]
    .sum()
    .sort_values(ascending=False)
)

# 4. Mostrar los resultados
print("\nMonto total por sucursal:")
print(montos_por_sucursal)

```

* POdemos hacer preguntas

```
Cual es el producto mas rentable para el banco? Quiero saberlo analizando los montos por producto y ordenandolos de mayor a menor.  Usa solo los datos diponilbes en la planilla
```

```
Cuantas operaciones hay por sucursal?
```

## Algunas preguntas utiles e Interesantes

```
Actuá como un analista de datos con experiencia en estrategia de negocios.

A partir de los datos del archivo Excel adjunto, identificá **10 KPI y preguntas de negocio relevantes** que podamos explorar para obtener información útil para la toma de decisiones estratégicas.

Para cada propuesta, indicá:

- **KPI:** Nombre del indicador.
- **Pregunta de negocio:** ¿Qué queremos descubrir?
- **Valor estratégico:** ¿Para qué nos serviría conocer esta información?

**Instrucciones:**
- Priorizá los indicadores que aporten mayor valor al negocio.
- Considerá aspectos como rentabilidad, comportamiento de clientes, productos, operaciones y tendencias, siempre que los datos lo permitan.
- Proponé únicamente indicadores que puedan calcularse con las columnas disponibles.
- No inventes datos ni supongas que existen variables que no están presentes.
- No realices todavía los cálculos ni generes gráficos.
- No modifiques el archivo original.

**Formato de respuesta:**
- Presentá exactamente 10 propuestas.
- Utilizá bullets cortos y concretos.
- Evitá explicaciones extensas.
- Ordená las propuestas de mayor a menor relevancia estratégica.
- NO LOS CALCULES. SOLO MOSTRALOS
```

> [NOTE]
> TIP: No pedirle el resultado de una la IA salvo que sea algo directo. Para cosas complejas conviene primero pedirle una planificacion, validarla y luego ahi decirle que lo haga
> Por eso aca le aclare que no lo calcule

* Ahora con esos KPI quiero que me arme un Dashboard

```
Actuá como un especialista en Business Intelligence (BI), análisis de datos y visualización de información ejecutiva.

Utilizando el archivo Excel adjunto y los 10 KPI identificados anteriormente, **creá un dashboard ejecutivo, visual e interactivo**, orientado a facilitar la toma de decisiones estratégicas del negocio.

### 1. Selección de indicadores
- Utilizá los KPI que identificamos previamente.
- Priorizá los indicadores de mayor relevancia estratégica.
- Calculá cada KPI utilizando exclusivamente los datos disponibles.
- No inventes valores ni utilices información externa.
- Si algún indicador no puede calcularse, explicá brevemente el motivo.

### 2. Diseño del dashboard
- Creá una nueva hoja llamada **Dashboard**.
- Organizá los KPI en tarjetas de indicadores principales.
- Incorporá gráficos adecuados para representar tendencias, comparaciones y distribuciones.
- Utilizá títulos claros y descriptivos.
- Aplicá un diseño profesional, moderno y fácil de interpretar.
- Utilizá una paleta de colores consistente.

### 3. Interactividad
Cuando sea posible, incorporá filtros para explorar los datos por:
- Período.
- Producto.
- Sucursal.
- Estado de la transacción.

Incluí únicamente filtros correspondientes a columnas existentes.

### 4. Visualizaciones
Seleccioná el tipo de gráfico más apropiado para cada indicador:
- Barras para comparaciones.
- Líneas para tendencias temporales.
- Tarjetas para indicadores principales.
- Otros gráficos cuando aporten valor al análisis.

Evitá gráficos innecesarios o visualizaciones que dificulten la interpretación.

### 5. Interpretación de resultados
Agregá una sección de **Hallazgos principales** que incluya:
- Tres conclusiones relevantes basadas en los datos.
- Posibles oportunidades de mejora.
- Aspectos que merezcan una investigación adicional.

### Restricciones
- No modifiques los datos originales.
- No elimines hojas ni tablas existentes.
- No inventes información.
- No utilices indicadores que no puedan calcularse con los datos disponibles.
- Si alguna funcionalidad no está disponible, indicá la limitación en lugar de simular su implementación.

**Resultado esperado:** Un dashboard ejecutivo dentro del archivo Excel, con indicadores calculados, visualizaciones claras y filtros cuando estén disponibles, que permita comprender rápidamente el desempeño del negocio e identificar oportunidades de mejora.
```

## Agente Investigador

* Vamos a dejar trabando una investigacion con el agente invesigador antes de un break
* El agente investigador consulta en muchos sitios web, lo hace en un segundo plano y tarda
* Copilot comun tambien busca en internet, pero el agente Investigador (Researcher) busca dependiendo el tema 100+

```
Investigá los principales indicadores económicos de **[PAÍS]** correspondientes al período **enero a diciembre de 2025**, con un desglose mensual.

Necesito recopilar los siguientes indicadores:

1. PIB per cápita en dólares estadounidenses.
2. Crecimiento del PIB (%).
3. Inflación (%).
4. Tasa de desempleo (%).
5. Población total.

### Instrucciones de investigación

- Investigá los indicadores para cada uno de los 12 meses de 2025.
- Priorizá fuentes oficiales y organismos internacionales, especialmente el Banco Mundial, el Fondo Monetario Internacional, el banco central y las instituciones estadísticas nacionales.
- Utilizá múltiples fuentes para contrastar los valores cuando existan diferencias.
- Identificá si los datos son definitivos, provisionales o estimaciones.
- No conviertas automáticamente indicadores anuales en mensuales.
- Cuando un indicador solamente esté disponible con frecuencia trimestral o anual, indicá expresamente esa limitación.
- No inventes valores ni completes datos faltantes mediante suposiciones.

### Formato de presentación

Presentá los resultados en una tabla estructurada con:

- Una fila por mes, desde enero hasta diciembre de 2025.
- Una columna por indicador económico.
- Unidades de medida claramente identificadas.

### Fuentes y metodología

Incluí también:

- Fuente de cada indicador.
- Enlace a la fuente original.
- Período de referencia.
- Fecha de publicación o actualización, cuando esté disponible.
- Definición utilizada cuando existan distintas metodologías.
- Explicación de las diferencias encontradas entre fuentes.

### Consideraciones importantes

- Para el PIB per cápita, identificá si existen datos mensuales oficiales. Si solamente hay datos anuales, no los distribuyas artificialmente entre los meses.
- Para el crecimiento del PIB, especificá si se trata de una variación interanual, intertrimestral o anual.
- Para la inflación, diferenciá la variación mensual de la interanual.
- Para el desempleo, identificá si corresponde a datos mensuales, trimestrales o promedios anuales.
- Para la población, aclar á si se utilizan estimaciones demográficas o mediciones oficiales.

### Resultado esperado

1. Tabla comparativa mensual de los indicadores económicos.
2. Referencias y enlaces a las fuentes utilizadas.
3. Notas metodológicas sobre disponibilidad y comparabilidad.
4. Breve análisis de la evolución económica del país durante 2025, destacando tendencias, variaciones relevantes y posibles relaciones entre los indicadores.

**Importante:** Si un indicador no está disponible para determinado mes o no puede verificarse con fuentes confiables, indicá "No disponible" en lugar de inventar valores.

Como resultado quiero que armes un Ecel
```

---
# BREAK
Hasta las 11
---

# EDA (Analisis Exploratorio de Datos)

* Visualizacion de los datos
* (Datos) -> Informacion

* Matplotlib
  * Libreria de Python para graficar
    * https://matplotlib.org/
    * https://matplotlib.org/stable/gallery/index
      * Miren la cantidad de graficos que hay
     

## Grafico de Pie

* Prompt

```
Haceme en matplotlib un diagrama de Pie donde se vea el monto por sucursal y otro donde se vea el monto por producto basandose solamente en los datos del excel. Mostrar las leyedas. Utilizar los 5 productos o sucursales con mas monto. Agrupar los restantes en "Otros"
```

* Grafico

<img width="1586" height="1019" alt="image" src="https://github.com/user-attachments/assets/2f14f211-6a87-4153-b480-a2b47237cf33" />

* Codigo python

```python
import pandas as pd
import matplotlib.pyplot as plt

# 1. Cargar el archivo Excel
df = pd.read_excel("OB-OperacionesBancarias.xlsx")

# 2. Calcular el monto total por producto
montos = (
    df.groupby("Producto")["Monto"]
    .sum()
    .sort_values(ascending=False)
)

# 3. Seleccionar los 5 productos con mayores montos
top_5 = montos.head(5)

# 4. Agrupar los productos restantes en "Otros"
otros = montos.iloc[5:].sum()

datos = pd.concat([
    top_5,
    pd.Series({"Otros": otros})
])

# 5. Definir los colores
colores = [
    "#126782",
    "#27A3A1",
    "#76B5C5",
    "#E4A347",
    "#6A81B5",
    "#B5BEC9"
]

# 6. Crear el gráfico
fig, ax = plt.subplots(figsize=(12, 6.5))

fig.subplots_adjust(
    left=0.04,
    right=0.66,
    top=0.88,
    bottom=0.08
)

wedges, texts, autotexts = ax.pie(
    datos.values,
    colors=colores,
    startangle=90,
    counterclock=False,
    autopct=lambda p: f"{p:.1f}%" if p >= 3 else "",
    pctdistance=0.75,
    wedgeprops={
        "edgecolor": "white",
        "linewidth": 1.5
    }
)

# 7. Agregar título
ax.set_title(
    "Monto por producto | Top 5 + Otros",
    fontsize=17,
    fontweight="bold",
    pad=20
)

# 8. Agregar leyenda
ax.legend(
    wedges,
    [
        f"{producto} | ${monto:,.2f}"
        for producto, monto in datos.items()
    ],
    title="Producto y monto acumulado",
    loc="center left",
    bbox_to_anchor=(1.01, 0.5),
    fontsize=10,
    frameon=False
)

# 9. Mantener la forma circular
ax.axis("equal")

# 10. Mostrar el gráfico
plt.show()

```

> [!NOTE]
> TIP: Super importante ir guardandonos los codigos para poder probarlos con otros excel con las mismas columnas o con mas datos

## Grafico de barras horizontales

* Prompt

```
Generar con Matplotlib un grafico de barras horizontales con la suma de monto por producto ordenado de mayor a menor
```

* Grafico

<img width="1417" height="736" alt="image" src="https://github.com/user-attachments/assets/880db586-a072-4121-aac0-50a17346a3c2" />

## Grafico de BoxPlot

* Prompt

```
Gener un boxplot en MatPlotLiv que muestre la distribucion del monton entre sucursales. Identidicar medianas y valores atipicos. Lo queiro vertical, solo con las 5 sucursales que muevan mas dinero
```

* Grafico

<img width="1417" height="736" alt="image" src="https://github.com/user-attachments/assets/9e6bc87b-3fde-449d-b595-ccf947559ee6" />

* Conclusiones

```
* Medianas similares: Las cinco sucursales presentan medianas relativamente cercanas, entre $3.289 y $3.778.
* Manatí tiene la mediana más alta: Sus operaciones tienen una mediana de $3.778,33, seguida por Guaynabo ($3.675,41).
* Ponce tiene la mediana más baja: Su valor de $3.289,43 indica que el 50 % de sus operaciones registra montos inferiores a esa cifra.
* Distribuciones asimétricas: Se observan operaciones de importes considerablemente superiores a los valores centrales.
* Presencia de valores atípicos: Todas las sucursales presentan operaciones con montos excepcionalmente altos respecto de su * distribución habitual.
* Los valores atípicos pueden influir en los totales: Un número relativamente pequeño de operaciones de gran importe puede elevar significativamente el monto acumulado.
* Mayor monto total no significa mayor operación típica: Manatí lidera por monto acumulado, pero las diferencias entre medianas son mucho menores que las diferencias entre los importes individuales.
* Posible influencia del tipo de producto: Las operaciones de préstamos hipotecarios podrían explicar parte de los valores extremos. Esta hipótesis requiere analizar los montos por producto.
```
  
 
## Grafico de Dispersion / Scatter

* Prompt
```
Generar un scatter plot con MatPlotLib donde cada unto represente una sucursal. En el X ponemos la cantidad de operaciones. En el Eje Y ponemos el monto promedio. El size del punto es el total registrado. Poner las leyendas. Utilizar solo las 5 sucursales que mueven mas dinero 
```

* Grafico

<img width="1417" height="736" alt="image" src="https://github.com/user-attachments/assets/219bc1d3-5963-46ce-a95a-84f66b6e2b08" />

