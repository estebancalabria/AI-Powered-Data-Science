# Laboratorio 0200-02: Investigación económica con el Agente Investigador

**Duración estimada:** 30-40 minutos  
**Herramientas:** Microsoft 365 Copilot (Agente Investigador) y Microsoft Excel.

## Escenario

Una institución financiera está evaluando oportunidades de expansión en América Latina.

El equipo de análisis necesita recopilar información económica de diferentes países para identificar mercados que merezcan una investigación más profunda.

Para realizar esta tarea utilizaremos el **Agente Investigador (Researcher)** de Microsoft 365 Copilot, que permite investigar información procedente de múltiples fuentes, contrastar resultados y elaborar informes con referencias.

El objetivo es construir un dataset con indicadores económicos reales que posteriormente pueda utilizarse para realizar análisis comparativos en Excel.

## Objetivos

Al finalizar el laboratorio, podrás:

- Utilizar el Agente Investigador para recopilar información de Internet.
- Investigar indicadores económicos de distintos países.
- Consultar y contrastar múltiples fuentes.
- Identificar el origen de los datos recopilados.
- Organizar los resultados en un dataset estructurado.
- Crear un archivo Excel a partir de una investigación.
- Interpretar información económica para apoyar decisiones de negocio.

---

## Parte 1. Investigación de indicadores económicos

### Paso 1. Abrir el Agente Investigador

1. Ingresá a Microsoft 365 Copilot.
2. En la sección **Agentes**, seleccioná **Investigador (Researcher)**.
3. Iniciá una nueva conversación.

### Paso 2. Investigar los indicadores

Ingresá el siguiente prompt:

**Prompt:**

> Investigá los principales indicadores económicos de Argentina, Bolivia, Brasil, Chile, Colombia, México, Perú y Uruguay correspondientes al año 2024.
>
> Necesito recopilar los siguientes indicadores para cada país:
>
> 1. PIB per cápita en dólares estadounidenses.
> 2. Crecimiento anual del PIB (%).
> 3. Inflación anual (%).
> 4. Tasa de desempleo (%).
> 5. Población total.
>
> Priorizá fuentes oficiales y organismos internacionales, especialmente el Banco Mundial, el Fondo Monetario Internacional y las instituciones estadísticas nacionales.
>
> Realizá una investigación utilizando múltiples fuentes y contrastá los valores cuando encuentres diferencias.
>
> Presentá los resultados en una tabla estructurada, con una fila por país y una columna por indicador.
>
> Incluí también:
> - Fuente de cada indicador.
> - Enlace a la fuente original.
> - Año de referencia.
> - Definición utilizada cuando existan distintas metodologías.
>
> No inventes valores. Si un indicador no está disponible o no puede verificarse, indicalo expresamente.
>
> Después de recopilar los datos, explicá brevemente qué diferencias económicas relevantes observás entre los países.

### Paso 3. Revisar la investigación

Analizá los resultados obtenidos.

Verificá que:

- Se hayan incluido los ocho países.
- Los indicadores correspondan al año solicitado.
- Los valores provengan de fuentes identificables.
- Las fuentes utilizadas estén correctamente referenciadas.
- Las unidades sean consistentes.
- Los datos faltantes estén identificados.

**Preguntas para reflexionar:**

- ¿El agente consultó diferentes fuentes?
- ¿Qué organismos proporcionaron los datos?
- ¿Existen diferencias entre los valores publicados por distintas fuentes?
- ¿Por qué es importante verificar la metodología utilizada para calcular un indicador?

**Resultado esperado:** una investigación estructurada con indicadores económicos y referencias a sus fuentes originales.

---

## Parte 2. Construcción del dataset

### Paso 4. Preparar los datos para Excel

Continuá la conversación con el siguiente prompt:

**Prompt:**

> A partir de la investigación realizada, prepará un dataset para Microsoft Excel.
>
> Utilizá las siguientes columnas:
>
> - Pais
> - Anio
> - PIB_Per_Capita_USD
> - Crecimiento_PIB_Porcentaje
> - Inflacion_Porcentaje
> - Desempleo_Porcentaje
> - Poblacion
>
> Incluí una fila por país.
>
> Utilizá únicamente valores numéricos en las columnas de indicadores.
>
> No agregues símbolos de porcentaje, separadores de miles ni unidades dentro de las celdas numéricas.
>
> Conservá los valores faltantes como celdas vacías, sin reemplazarlos por cero.
>
> Generá un archivo Excel (.xlsx) si esta funcionalidad está disponible.
>
> Si no podés crear el archivo directamente, entregá los datos en formato CSV para poder importarlos en Excel.
>
> Además, proporcioná una tabla separada con las fuentes utilizadas para cada indicador y país, incluyendo sus enlaces originales.
>
> No modifiques ni completes valores que no hayan sido verificados.

### Paso 5. Crear el archivo Excel

1. Descargá el archivo generado por el agente, si está disponible.
2. Si el agente proporciona datos en formato CSV, copialos o descargalos e importalos en Excel.
3. Guardá el archivo con el nombre `IndicadoresEconomicosLatam.xlsx`.
4. Verificá que los valores numéricos se reconozcan correctamente.
5. Conservá las referencias a las fuentes en una hoja adicional denominada `Fuentes`.

**Resultado esperado:** un archivo Excel con los indicadores económicos de ocho países latinoamericanos y sus fuentes documentadas.

---

## Parte 3. Análisis comparativo en Excel

### Paso 6. Explorar los indicadores

Abrí el archivo `IndicadoresEconomicosLatam.xlsx`.

Utilizá las herramientas de Excel para responder:

1. ¿Qué país tiene el mayor PIB per cápita?
2. ¿Qué país presenta el mayor crecimiento económico?
3. ¿Cuál registra la mayor inflación?
4. ¿Qué país tiene la menor tasa de desempleo?
5. ¿Cuál tiene la mayor población?

### Paso 7. Comparar los países

Utilizando los datos recopilados:

1. Ordená los países según su PIB per cápita.
2. Compará las tasas de crecimiento económico.
3. Identificá diferencias importantes en los niveles de inflación.
4. Observá si existen países con indicadores económicos contrastantes.

**Preguntas para reflexionar:**

- ¿Un mayor PIB per cápita implica necesariamente un mayor crecimiento económico?
- ¿Podemos concluir que existe una relación entre inflación y desempleo?
- ¿Qué limitaciones tiene comparar países utilizando solamente estos indicadores?

---

## Parte 4. Interpretación de negocio

### Paso 8. Evaluar oportunidades de expansión

Regresá a la conversación con el Agente Investigador.

Ingresá el siguiente prompt:

**Prompt:**

> Una institución financiera está evaluando posibles oportunidades de expansión en América Latina.
>
> A partir de los indicadores económicos recopilados, identificá dos países que podrían resultar interesantes para realizar una investigación de mercado más profunda.
>
> Para cada país:
>
> 1. Explicá qué indicadores respaldan su selección.
> 2. Identificá posibles oportunidades.
> 3. Señalá riesgos económicos relevantes.
> 4. Indicá qué información adicional sería necesaria antes de tomar una decisión de inversión.
>
> Fundamentá las observaciones utilizando los datos y las fuentes investigadas.
>
> No presentes las conclusiones como recomendaciones definitivas de inversión.

### Paso 9. Evaluar las conclusiones

Revisá las recomendaciones del agente.

**Preguntas para reflexionar:**

- ¿Las conclusiones están respaldadas por los indicadores?
- ¿Qué información adicional necesitaríamos?
- ¿Los indicadores económicos son suficientes para decidir una expansión?
- ¿Qué riesgos existen al utilizar información incompleta?
- ¿Por qué es importante distinguir entre evidencia y recomendación?

---

## Parte 5. Validación de fuentes

### Paso 10. Verificar un indicador

1. Seleccioná uno de los indicadores recopilados.
2. Identificá la fuente original utilizada por el agente.
3. Abrí el enlace correspondiente.
4. Buscá el valor publicado para el país y año seleccionados.
5. Comparalo con el valor incorporado al archivo Excel.

**Preguntas para reflexionar:**

- ¿El valor coincide con la fuente?
- ¿El año de referencia es correcto?
- ¿Las unidades son equivalentes?
- ¿La definición del indicador coincide con la utilizada en la investigación?

---

## Conclusiones

Durante este laboratorio utilizamos el Agente Investigador para desarrollar un proceso de recopilación y organización de información económica:

1. **Investigación:** consultamos información de múltiples fuentes.
2. **Recopilación:** obtuvimos indicadores económicos de diferentes países.
3. **Validación:** identificamos y verificamos las fuentes.
4. **Estructuración:** organizamos los resultados en un dataset.
5. **Análisis:** comparamos indicadores mediante Excel.
6. **Interpretación:** exploramos posibles oportunidades de negocio.

El Agente Investigador permite acelerar tareas de investigación que tradicionalmente requieren consultar numerosas fuentes y recopilar información manualmente.

Sin embargo, el profesional debe verificar la exactitud de los valores, la comparabilidad de los indicadores y la validez de las conclusiones.

**Concepto clave:** La inteligencia artificial puede facilitar la investigación y recopilación de datos, pero la calidad del análisis depende de la confiabilidad de las fuentes y del criterio utilizado para interpretar la información.
