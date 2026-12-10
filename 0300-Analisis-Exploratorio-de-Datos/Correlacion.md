# Correlaciones y matrices de correlación

## Objetivos de aprendizaje

Al finalizar este contenido, los participantes podrán:

- Comprender qué es una correlación estadística.
- Interpretar el coeficiente de correlación de Pearson.
- Diferenciar correlaciones positivas, negativas y cercanas a cero.
- Comprender qué es una matriz de correlación.
- Interpretar un mapa de calor (heatmap).
- Identificar asociaciones entre variables financieras.
- Reconocer las limitaciones de la correlación y su diferencia con la causalidad.

---

## 1. ¿Qué es una correlación?

La **correlación** es una medida estadística que permite analizar la relación entre dos variables.

Nos ayuda a responder preguntas como:

- ¿Los clientes con mayores ingresos mantienen saldos promedio más altos?
- ¿Existe relación entre la antigüedad de un cliente y la cantidad de productos contratados?
- ¿Los clientes con mayores ingresos presentan menores porcentajes de endeudamiento?
- ¿Existe asociación entre el gasto con tarjeta y el ingreso mensual?

La correlación permite identificar dos características principales:

1. **Dirección:** indica si las variables tienden a aumentar juntas o si una tiende a disminuir cuando la otra aumenta.
2. **Intensidad:** indica qué tan fuerte es la asociación estadística.

Es importante comprender que una correlación describe una asociación, pero no demuestra que una variable provoque cambios en otra.

---

## 2. Coeficiente de correlación de Pearson

El **coeficiente de correlación de Pearson**, representado habitualmente mediante la letra `r`, mide la intensidad y dirección de una relación lineal entre dos variables numéricas.

Sus valores se encuentran entre **-1 y +1**.

### Interpretación

| Valor | Interpretación |
|---|---|
| **+1** | Correlación positiva perfecta |
| +0,7 a +0,99 | Correlación positiva fuerte |
| +0,3 a +0,69 | Correlación positiva moderada |
| Cerca de 0 | Correlación lineal débil o inexistente |
| -0,3 a -0,69 | Correlación negativa moderada |
| -0,7 a -0,99 | Correlación negativa fuerte |
| **-1** | Correlación negativa perfecta |

**Nota:** estos rangos son orientativos. No existen límites universales para clasificar la intensidad de una correlación. Su interpretación depende del contexto y del área de aplicación.

### Regla fundamental

**Cuanto más cerca de +1 o -1 se encuentra el coeficiente, más fuerte es la correlación lineal.**

**Cuanto más cerca de cero, más débil es la correlación lineal.**

El valor absoluto indica la intensidad, mientras que el signo indica la dirección.

Por ejemplo:

- `+0,90`: correlación positiva muy fuerte.
- `-0,90`: correlación negativa muy fuerte.
- `+0,05`: correlación lineal prácticamente inexistente.

Una correlación de `-0,90` es tan fuerte como una de `+0,90`, pero tiene dirección opuesta.

---

## 3. Correlación positiva

Una correlación positiva indica que, cuando una variable aumenta, la otra tiende a aumentar.

### Ejemplo bancario

Supongamos que analizamos:

- Ingreso mensual.
- Saldo promedio.

Si obtenemos:

**r = +0,85**

Podemos interpretar que existe una asociación lineal positiva fuerte entre ambas variables.

En términos generales, los clientes con mayores ingresos tienden a mantener saldos promedio más elevados.

Sin embargo, esto no significa que todos los clientes con mayores ingresos tengan necesariamente mayores saldos.

La correlación describe una tendencia estadística, no una regla individual.

---

## 4. Correlación negativa

Una correlación negativa indica que, cuando una variable aumenta, la otra tiende a disminuir.

### Ejemplo bancario

Supongamos que analizamos:

- Ingreso mensual.
- Porcentaje de endeudamiento.

Si obtenemos:

**r = -0,75**

Podemos interpretar que existe una asociación lineal negativa fuerte.

En términos generales, los clientes con mayores ingresos tienden a presentar menores porcentajes de endeudamiento.

Esto no significa que todos los clientes de ingresos elevados tengan niveles bajos de endeudamiento.

Tampoco demuestra que aumentar los ingresos provoque necesariamente una reducción del porcentaje de endeudamiento.

---

## 5. Correlación cercana a cero

Cuando el coeficiente de Pearson se encuentra cerca de cero, significa que no existe una asociación lineal importante entre las variables analizadas.

### Ejemplo bancario

Supongamos que obtenemos:

**r = +0,03**

Entre:

- Cantidad de transacciones mensuales.
- Saldo promedio.

Esto indica una asociación lineal prácticamente inexistente.

Sin embargo, debemos considerar una limitación importante.

**Una correlación de Pearson cercana a cero no significa necesariamente que las variables sean independientes.**

Podría existir una relación no lineal que Pearson no detecte adecuadamente.

Por eso, resulta conveniente complementar el análisis con visualizaciones.

---

# 6. ¿Qué es una matriz de correlación?

Una **matriz de correlación** es una tabla que presenta los coeficientes de correlación calculados entre todos los pares de variables seleccionadas.

En lugar de analizar cada relación por separado, podemos examinar simultáneamente múltiples asociaciones.

Por ejemplo, si tenemos cinco variables numéricas:

- Edad.
- Ingreso mensual.
- Saldo promedio.
- Gasto con tarjeta.
- Antigüedad del cliente.

Podemos construir una matriz de 5 × 5.

Cada celda representa la correlación entre dos variables.

### Ejemplo ilustrativo

| Variable | Edad | Ingreso | Saldo | Gasto |
|---|---:|---:|---:|---:|
| Edad | 1,00 | 0,30 | 0,45 | 0,20 |
| Ingreso | 0,30 | 1,00 | 0,80 | 0,65 |
| Saldo | 0,45 | 0,80 | 1,00 | 0,40 |
| Gasto | 0,20 | 0,65 | 0,40 | 1,00 |

*Los valores son ilustrativos y no corresponden al dataset del laboratorio.*

### Características de la matriz

**1. Es cuadrada**

Tiene la misma cantidad de filas y columnas.

**2. Es simétrica**

La correlación entre A y B es igual a la correlación entre B y A.

Por ejemplo:

`Corr(Ingreso, Saldo) = Corr(Saldo, Ingreso)`

**3. La diagonal principal contiene valores iguales a 1**

Cada variable tiene una correlación perfecta consigo misma, siempre que su varianza sea distinta de cero.

**4. Permite comparar múltiples relaciones**

Podemos identificar rápidamente los pares de variables que presentan asociaciones positivas, negativas o cercanas a cero.

### ¿Cómo interpretar la matriz?

En el ejemplo anterior:

- Ingreso y saldo presentan una correlación positiva fuerte de `+0,80`.
- Ingreso y gasto presentan una correlación positiva moderada de `+0,65`.
- Edad y gasto presentan una correlación positiva débil de `+0,20`.

Para identificar las relaciones más importantes debemos excluir:

- La diagonal principal.
- Los pares duplicados que aparecen por la simetría.

---

# 7. ¿Qué es un heatmap?

Un **heatmap**, o mapa de calor, es una visualización que utiliza colores para representar valores numéricos.

Cuando se aplica a una matriz de correlación, permite identificar visualmente la intensidad y dirección de las asociaciones.

En lugar de examinar una tabla con numerosos coeficientes, podemos reconocer patrones mediante una escala de colores.

### ¿Cómo funciona?

Cada celda representa la correlación entre dos variables.

El color depende del valor del coeficiente.

Una configuración habitual utiliza:

| Correlación | Representación visual |
|---|---|
| Cercana a +1 | Color intenso asociado con valores positivos |
| Cercana a 0 | Color neutro |
| Cercana a -1 | Color intenso asociado con valores negativos |

Por ejemplo, podemos utilizar:

- Azul para correlaciones positivas.
- Blanco para correlaciones cercanas a cero.
- Rojo para correlaciones negativas.

Los colores pueden variar según la herramienta y la configuración.

**No debemos interpretar el color sin revisar la escala utilizada.**

### Buenas prácticas para un heatmap

Para facilitar su interpretación conviene:

1. Utilizar una escala fija entre `-1` y `+1`.
2. Centrar la escala de colores en cero.
3. Mostrar los nombres de las variables.
4. Incluir una leyenda de colores.
5. Mostrar los coeficientes numéricos cuando sea posible.
6. Evitar escalas que exageren visualmente diferencias pequeñas.

El heatmap permite identificar rápidamente relaciones interesantes, pero no reemplaza la interpretación estadística.

---

# 8. Ejemplo: comportamiento financiero de clientes bancarios

Consideremos un dataset sintético de 500 clientes bancarios.

Cada registro contiene información como:

- Edad.
- Ingreso mensual.
- Saldo promedio.
- Gasto mensual con tarjeta.
- Antigüedad como cliente.
- Cantidad de productos contratados.
- Transacciones mensuales.
- Porcentaje de endeudamiento.

Podemos utilizar estas variables para construir una matriz de correlación de Pearson.

### Correlaciones del dataset de referencia

| Variables | Pearson | Interpretación |
|---|---:|---|
| Antigüedad ↔ Productos | +0,719 | Positiva fuerte |
| Ingresos ↔ Saldo | +0,630 | Positiva moderada |
| Ingresos ↔ Gasto tarjeta | +0,503 | Positiva moderada |
| Ingresos ↔ Endeudamiento | -0,362 | Negativa moderada |
| Saldo ↔ Transacciones | -0,048 | Prácticamente nula |

Estas correlaciones fueron generadas artificialmente mediante reglas matemáticas y variación aleatoria.

**No representan relaciones observadas en clientes bancarios reales.**

### Interpretación de los resultados

**Antigüedad y cantidad de productos (+0,719)**

Existe una asociación positiva fuerte.

En el dataset, los clientes con mayor antigüedad tienden a tener más productos contratados.

**Ingresos y saldo promedio (+0,630)**

Existe una asociación positiva moderada.

Los clientes con mayores ingresos tienden a mantener saldos más elevados.

**Ingresos y gasto con tarjeta (+0,503)**

Existe una asociación positiva moderada.

El gasto con tarjeta tiende a aumentar a medida que aumentan los ingresos.

**Ingresos y porcentaje de endeudamiento (-0,362)**

Existe una asociación negativa moderada.

Los clientes con mayores ingresos tienden a presentar menores porcentajes de endeudamiento.

**Saldo promedio y transacciones mensuales (-0,048)**

La correlación lineal es prácticamente inexistente.

En este dataset, no encontramos una asociación lineal importante entre ambas variables.

---

# 9. Correlación no implica causalidad

Esta es una de las limitaciones más importantes del análisis de correlaciones.

**Dos variables pueden estar correlacionadas sin que una sea la causa de la otra.**

### Ejemplo bancario

Supongamos que encontramos una correlación positiva entre:

- Antigüedad del cliente.
- Cantidad de productos contratados.

¿Podemos concluir que permanecer más años en el banco provoca que los clientes contraten más productos?

No necesariamente.

Podrían intervenir otros factores:

- Edad del cliente.
- Nivel de ingresos.
- Segmento comercial.
- Necesidades financieras.
- Estrategias comerciales de la institución.

La correlación describe una asociación, pero no identifica automáticamente su causa.

### Variables de confusión

Una variable de confusión es una tercera variable que puede influir en la relación observada entre otras dos.

Por ejemplo, podríamos encontrar una asociación entre edad y saldo promedio.

Sin embargo, parte de esa relación podría estar asociada con diferencias de ingresos.

Para comprender mejor la situación, podríamos investigar las relaciones entre las tres variables.

Una matriz de correlación puede ayudar a identificar asociaciones adicionales, pero no permite establecer causalidad por sí sola.

---

# 10. Limitaciones de la correlación de Pearson

Aunque Pearson es una medida ampliamente utilizada, debemos conocer sus limitaciones.

## 10.1. Mide relaciones lineales

Pearson está diseñado para medir asociaciones lineales.

Dos variables pueden presentar una relación no lineal importante y tener un coeficiente cercano a cero.

Por eso, conviene complementar el análisis con diagramas de dispersión.

## 10.2. Es sensible a valores extremos

Una observación extraordinariamente elevada o baja puede modificar considerablemente el coeficiente.

Antes de interpretar una correlación, debemos investigar la existencia de valores atípicos.

## 10.3. No demuestra causalidad

Una asociación fuerte no significa que una variable provoque cambios en otra.

## 10.4. Puede verse afectado por variables de confusión

Una tercera variable puede influir en la asociación observada.

## 10.5. Depende de la calidad de los datos

Valores faltantes, errores de registro, filtros y problemas de selección pueden modificar los resultados.

## 10.6. No todas las variables son apropiadas

Los identificadores numéricos, por ejemplo, no deberían incluirse automáticamente en una matriz de correlación.

Aunque un identificador contenga números, estos pueden no representar una magnitud con significado estadístico.

---

# 11. Correlación de Pearson y Spearman

Pearson no es la única medida de correlación disponible.

Otra alternativa habitual es la correlación de Spearman.

| Característica | Pearson | Spearman |
|---|---|---|
| Relación que mide | Lineal | Monotónica |
| Datos utilizados | Valores numéricos | Rangos de los valores |
| Sensibilidad a valores extremos | Mayor | Generalmente menor |
| Uso habitual | Relaciones lineales | Relaciones monotónicas, incluidas algunas no lineales |

Una relación monotónica es aquella en la que una variable tiende a aumentar o disminuir consistentemente cuando cambia la otra, aunque la relación no sea lineal.

La elección entre Pearson y Spearman depende de las características de los datos y de la relación que queremos investigar.

---

# 12. Interpretación profesional de una matriz de correlación

Una matriz de correlación no debería interpretarse simplemente buscando los números más altos.

Un análisis profesional requiere considerar:

### 1. Intensidad

¿Qué tan cerca se encuentra el coeficiente de +1 o -1?

### 2. Dirección

¿La asociación es positiva o negativa?

### 3. Significado

¿Tiene sentido la relación desde la perspectiva del negocio?

### 4. Calidad de datos

¿Existen valores faltantes, errores o valores extremos que puedan afectar el resultado?

### 5. Variables adicionales

¿Podrían existir otras variables que expliquen parte de la asociación?

### 6. Utilidad

¿La relación observada ayuda a comprender mejor el problema que estamos investigando?

### 7. Verificación

¿Podemos comprobar la relación mediante un diagrama de dispersión u otro análisis complementario?

**Una matriz de correlación es una herramienta para descubrir relaciones que merecen investigación, no un mecanismo para establecer conclusiones definitivas.**

---

# 13. Correlaciones asistidas por inteligencia artificial

Los agentes de inteligencia artificial pueden ayudarnos a realizar análisis de correlación mediante instrucciones en lenguaje natural.

Por ejemplo, podemos solicitar:

- Calcular una matriz de correlación.
- Identificar las asociaciones más fuertes.
- Generar un heatmap.
- Explicar correlaciones positivas y negativas.
- Crear diagramas de dispersión para determinados pares.
- Investigar posibles valores atípicos.
- Proponer interpretaciones que posteriormente debemos verificar.

Cuando el entorno permite ejecutar código, estas tareas pueden realizarse mediante bibliotecas de análisis de datos.

En Python, por ejemplo, Pandas permite calcular matrices de correlación y Matplotlib puede utilizarse para construir visualizaciones.

Sin embargo, debemos comprobar que los cálculos realmente se hayan ejecutado sobre los datos correctos.

También debemos verificar que el agente haya seleccionado las variables apropiadas.

**La inteligencia artificial puede acelerar el análisis, pero la interpretación y validación siguen siendo responsabilidad del profesional.**

---

# 14. Conclusiones

La correlación permite estudiar asociaciones estadísticas entre pares de variables.

El coeficiente de Pearson mide la intensidad y dirección de una relación lineal mediante valores comprendidos entre -1 y +1.

Una matriz de correlación permite analizar simultáneamente múltiples pares de variables.

Un heatmap facilita la interpretación visual de estas relaciones mediante colores.

Estas herramientas resultan especialmente útiles durante el Análisis Exploratorio de Datos.

Sin embargo, debemos recordar que:

- Una correlación positiva no implica causalidad.
- Una correlación negativa no representa necesariamente una relación perjudicial.
- Una correlación cercana a cero no descarta relaciones no lineales.
- Una correlación fuerte puede verse afectada por valores extremos o variables adicionales.
- Los resultados deben interpretarse dentro del contexto del negocio.

**El objetivo no es encontrar las correlaciones más altas, sino comprender qué relaciones existen, qué significan y cuáles merecen una investigación más profunda.**

---

## Conceptos clave

- **Correlación:** medida de asociación entre variables.
- **Pearson:** coeficiente que mide asociación lineal.
- **Correlación positiva:** las variables tienden a aumentar juntas.
- **Correlación negativa:** una variable tiende a disminuir cuando la otra aumenta.
- **Correlación cercana a cero:** asociación lineal débil o inexistente.
- **Matriz de correlación:** tabla de coeficientes entre pares de variables.
- **Heatmap:** visualización que representa valores mediante colores.
- **Causalidad:** relación de causa y efecto.
- **Variable de confusión:** variable adicional que puede influir en una asociación observada.
- **Spearman:** coeficiente de correlación basado en rangos.
- **Scatter plot:** gráfico utilizado para visualizar relaciones entre dos variables numéricas.

---
