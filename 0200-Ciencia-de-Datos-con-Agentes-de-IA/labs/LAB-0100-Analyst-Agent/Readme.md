# Laboratorio 0200-01: Análisis de operaciones bancarias con el Agente Analista

**Duración estimada:** 30-40 minutos  
**Herramientas:** Microsoft Excel con Copilot y Microsoft 365 Copilot (Agente Analista)

## Escenario

Un banco necesita analizar las operaciones comerciales realizadas por sus sucursales durante un trimestre.

El área comercial quiere comprender cómo se distribuyen las operaciones, qué productos generan mayores comisiones y qué diferencias existen entre sucursales y canales de atención.

Para realizar este análisis utilizaremos inteligencia artificial en dos etapas:

1. **Copilot en Excel:** para generar un conjunto de datos ficticios.
2. **Agente Analista:** para explorar los datos, realizar cálculos estadísticos y obtener conclusiones.

El objetivo es experimentar con el análisis de datos mediante lenguaje natural, sin necesidad de escribir fórmulas o código manualmente.

## Objetivos

Al finalizar el laboratorio, podrás:

- Generar un conjunto de datos ficticios utilizando Copilot en Excel.
- Analizar un archivo Excel mediante el Agente Analista.
- Obtener sumatorias, promedios y otras estadísticas descriptivas.
- Realizar agrupaciones y comparaciones.
- Formular preguntas de seguimiento para profundizar un análisis.
- Interpretar resultados desde una perspectiva de negocio.

---

## Parte 1. Creación del dataset con Copilot en Excel

### Paso 1. Crear el archivo

1. Abrí Microsoft Excel.
2. Creá un libro en blanco.
3. Guardalo con el nombre `OperacionesBancarias.xlsx`.
4. Abrí Copilot en Excel.

### Paso 2. Generar los datos

Ingresá el siguiente prompt:

**Prompt:**

> Generá una tabla con 200 operaciones bancarias ficticias correspondientes al primer trimestre de 2026.
>
> La tabla debe contener las siguientes columnas:
>
> - ID_Operacion: identificador único de cada operación.
> - Fecha: fecha comprendida entre el 1 de enero y el 31 de marzo de 2026.
> - Sucursal: Centro, Norte, Sur, Este u Oeste.
> - Producto: Préstamo, Tarjeta, Cuenta o Seguro.
> - Canal: Sucursal, Web o App.
> - Importe: importe positivo de la operación, expresado en pesos.
> - Comision: comisión generada por la operación, expresada en pesos.
> - Cliente: identificador ficticio del cliente.
>
> Generá datos variados y coherentes que permitan realizar análisis estadísticos y comparaciones.
>
> Utilizá categorías consistentes, fechas válidas, identificadores únicos de operación y valores numéricos positivos.
>
> La comisión debe ser menor que el importe de la operación.
>
> Insertá los datos en una tabla de Excel.

### Paso 3. Revisar los datos

Verificá que:

- La tabla contenga 200 operaciones.
- Las columnas tengan los nombres solicitados.
- Las fechas correspondan al trimestre indicado.
- Los importes y las comisiones sean numéricos.
- No existan identificadores de operación duplicados.
- Los datos estén organizados como una tabla de Excel.

Si Copilot genera menos de 200 registros, solicitale que complete los registros faltantes manteniendo la estructura y los criterios definidos.

**Resultado esperado:** un archivo Excel con 200 operaciones ficticias, preparado para su análisis.

---

## Parte 2. Análisis inicial con el Agente Analista

### Paso 4. Abrir el Agente Analista

1. Ingresá a Microsoft 365 Copilot.
2. En la sección **Agentes**, seleccioná **Analista (Analyst)**.
3. Iniciá una nueva conversación.
4. Adjuntá el archivo `OperacionesBancarias.xlsx`.

### Paso 5. Comprender el dataset

Ingresá el siguiente prompt:

**Prompt:**

> Analizá el archivo adjunto.
>
> Describí su estructura, identificá las columnas disponibles y explicá qué representa cada una.
>
> Indicá cuántos registros contiene y qué tipos de análisis podemos realizar con esta información.
>
> No modifiques los datos.

**Observá:**

- ¿El agente identifica correctamente las columnas?
- ¿Reconoce los tipos de datos?
- ¿Comprende el significado de las variables?
- ¿Propone análisis relevantes?

---

## Parte 3. Cálculos y estadísticas descriptivas

### Paso 6. Calcular estadísticas generales

Ingresá el siguiente prompt:

**Prompt:**

> Calculá las siguientes estadísticas sobre las operaciones:
>
> 1. Cantidad total de operaciones.
> 2. Suma total de los importes.
> 3. Suma total de las comisiones.
> 4. Importe promedio por operación.
> 5. Importe mínimo.
> 6. Importe máximo.
> 7. Comisión promedio por operación.
>
> Presentá los resultados en una tabla e indicá qué operaciones realizaste para obtenerlos.

**Observá:**

- ¿El agente realiza los cálculos sobre los datos?
- ¿Presenta los resultados correctamente?
- ¿Permite identificar el procedimiento utilizado?

### Paso 7. Profundizar en las estadísticas

Ingresá el siguiente prompt:

**Prompt:**

> Analizá la distribución de los importes de las operaciones.
>
> Calculá:
>
> - Media.
> - Mediana.
> - Moda, si corresponde.
> - Desviación estándar.
> - Primer cuartil (Q1).
> - Tercer cuartil (Q3).
>
> Explicá brevemente qué representa cada medida y qué podemos interpretar a partir de los resultados.

**Preguntas para reflexionar:**

- ¿La media y la mediana son similares?
- ¿Existen operaciones que puedan influir considerablemente en el promedio?
- ¿Qué nos indica la desviación estándar?
- ¿Por qué no alcanza con conocer solamente el promedio?

---

## Parte 4. Agrupaciones y comparaciones

### Paso 8. Analizar las sucursales

Ingresá el siguiente prompt:

**Prompt:**

> Agrupá las operaciones por sucursal.
>
> Para cada sucursal calculá:
>
> - Cantidad de operaciones.
> - Importe total.
> - Importe promedio.
> - Comisión total.
> - Comisión promedio.
>
> Presentá los resultados en una tabla ordenada de mayor a menor comisión total.
>
> Identificá qué sucursal genera mayores comisiones y cuál registra más operaciones.

**Preguntas para reflexionar:**

- ¿La sucursal con más operaciones es también la que genera mayores comisiones?
- ¿Qué diferencias existen entre volumen de operaciones e ingresos por comisiones?
- ¿Qué información adicional necesitaríamos para evaluar el desempeño comercial de una sucursal?

### Paso 9. Analizar los productos

Ingresá el siguiente prompt:

**Prompt:**

> Analizá las operaciones agrupadas por producto.
>
> Calculá la cantidad de operaciones, el importe total y la comisión total de cada producto.
>
> Identificá qué producto concentra la mayor cantidad de operaciones y cuál genera mayores comisiones.
>
> Explicá las diferencias encontradas.

### Paso 10. Comparar canales de atención

Ingresá el siguiente prompt:

**Prompt:**

> Compará las operaciones realizadas mediante Sucursal, Web y App.
>
> Calculá para cada canal:
>
> - Cantidad de operaciones.
> - Porcentaje sobre el total de operaciones.
> - Importe promedio.
> - Comisión total.
>
> Presentá los resultados en una tabla.
>
> ¿Qué diferencias observás entre los canales?

---

## Parte 5. Interpretación de resultados

### Paso 11. Identificar hallazgos

Ingresá el siguiente prompt:

**Prompt:**

> A partir de todos los análisis realizados, identificá cinco hallazgos relevantes sobre las operaciones bancarias.
>
> Para cada hallazgo:
>
> 1. Describí qué muestran los datos.
> 2. Indicá qué cálculos respaldan la observación.
> 3. Explicá su posible importancia para el negocio.
>
> Diferenciá claramente los resultados calculados de las interpretaciones o hipótesis.

### Paso 12. Formular nuevas preguntas

Ingresá el siguiente prompt:

**Prompt:**

> Actuá como un analista de datos que trabaja para el área comercial de un banco.
>
> A partir de la información disponible, proponé cinco preguntas adicionales que sería interesante investigar.
>
> Para cada pregunta, indicá:
>
> - Qué queremos comprender.
> - Qué columnas utilizaríamos.
> - Qué análisis realizaríamos.
> - Qué utilidad podría tener para el negocio.
>
> No realices todavía los análisis.

---

## Parte 6. Validación de los resultados

### Paso 13. Revisar el procedimiento

Ingresá el siguiente prompt:

**Prompt:**

> Explicá cómo realizaste los cálculos estadísticos y las agrupaciones anteriores.
>
> Si utilizaste código Python, mostrá el código correspondiente a la suma de comisiones por sucursal.
>
> Indicá qué columnas utilizaste y cómo se obtuvieron los resultados.

Revisá la respuesta y, si el agente muestra código, identificá las instrucciones utilizadas para agrupar y sumar los valores.

### Paso 14. Comprobar un resultado en Excel

1. Regresá al archivo `OperacionesBancarias.xlsx`.
2. Seleccioná la columna `Comision`.
3. Utilizá la barra de estado de Excel o una fórmula de suma para obtener la comisión total.
4. Compará el resultado con el informado por el Agente Analista.

**Pregunta para reflexionar:**

¿Por qué es importante verificar los resultados obtenidos mediante inteligencia artificial, incluso cuando se presentan correctamente y parecen razonables?

---

## Conclusiones

Durante este laboratorio utilizamos inteligencia artificial para recorrer distintas etapas de un análisis de datos:

1. **Generación:** creamos un dataset ficticio con Copilot en Excel.
2. **Comprensión:** identificamos la estructura y el significado de los datos.
3. **Cálculo:** obtuvimos sumatorias y estadísticas descriptivas.
4. **Exploración:** realizamos agrupaciones y comparaciones.
5. **Interpretación:** identificamos hallazgos y formulamos nuevas preguntas.
6. **Validación:** comprobamos un resultado utilizando Excel.

El Agente Analista permite expresar objetivos analíticos mediante lenguaje natural y obtener resultados sin escribir manualmente cada fórmula o procedimiento.

Sin embargo, el profesional sigue siendo responsable de comprender los datos, formular preguntas relevantes y validar las conclusiones.

**Concepto clave:** La inteligencia artificial facilita la ejecución de análisis, pero el valor de la ciencia de datos está en transformar esos resultados en conocimiento útil para resolver problemas.
