# Laboratorio: Identificación de Features, Labels y Variables a Descartar

## Objetivos

En este laboratorio aprenderemos a identificar las variables que pueden utilizarse para entrenar un modelo de Machine Learning.

Al finalizar, podremos:

- Diferenciar **features** y **labels**.
- Identificar la variable objetivo de un problema supervisado.
- Reconocer variables que no deberían utilizarse durante el entrenamiento.
- Comprender el concepto de **Data Leakage (fuga de información)**.
- Utilizar Microsoft 365 Copilot para analizar y validar nuestras decisiones.

**Duración estimada:** 10-15 minutos.

---

## Escenario

Una institución financiera quiere desarrollar un modelo de Machine Learning que permita estimar si un cliente incumplirá las obligaciones de un préstamo.

El objetivo es identificar posibles incumplimientos durante los **12 meses posteriores al otorgamiento del préstamo**.

El banco dispone de información histórica sobre préstamos otorgados y conoce cuáles registraron incumplimientos durante ese período.

El equipo de ciencia de datos necesita determinar qué variables podrían utilizarse para entrenar el modelo.

Antes de comenzar, debemos identificar:

1. Qué queremos predecir.
2. Qué información estará disponible al momento de otorgar el préstamo.
3. Qué variables pueden utilizarse como entradas.
4. Qué información debe excluirse para evitar errores o fuga de información.

---

## Paso 1. Analizar las variables disponibles

El dataset histórico contiene las siguientes columnas:

| Variable | Descripción |
|---|---|
| `ID_Cliente` | Identificador único del cliente. |
| `Edad` | Edad del cliente al solicitar el préstamo. |
| `IngresoMensual` | Ingreso mensual declarado al solicitar el préstamo. |
| `MontoPrestamo` | Importe del préstamo otorgado. |
| `AntiguedadLaboral` | Años de antigüedad laboral al momento de la solicitud. |
| `HistorialAtrasos` | Cantidad de atrasos registrados antes del otorgamiento. |
| `PorcentajeEndeudamiento` | Porcentaje de ingresos comprometidos en obligaciones financieras al momento de la solicitud. |
| `Incumplimiento` | Indica si el préstamo registró incumplimiento durante los 12 meses posteriores al otorgamiento. Valores: 0 = No, 1 = Sí. |
| `FechaIncumplimiento` | Fecha en que se produjo el incumplimiento, cuando corresponde. |
| `MontoRecuperado` | Importe recuperado mediante gestiones posteriores al incumplimiento. |

---

## Paso 2. Identificar Features y Label

Antes de utilizar Copilot, analizá las variables.

### Preguntas

1. ¿Cuál es la variable objetivo (*label*)?
2. ¿Qué columnas podrían utilizarse como *features*?
3. ¿Qué columnas deberían descartarse?
4. ¿Qué variables contienen información que no estaría disponible al momento de realizar la predicción?
5. ¿Qué problemas podrían aparecer si utilizamos esa información para entrenar el modelo?

Recordá:

- **Features:** variables de entrada utilizadas por el modelo.
- **Label o Target:** resultado que queremos predecir.
- **Data Leakage:** utilización indebida de información que no debería estar disponible durante el entrenamiento o la predicción.

---

## Paso 3. Analizar el escenario con Copilot

Abrí Microsoft 365 Copilot y copiá el siguiente prompt:

> Actuá como un especialista en Machine Learning.
>
> Una institución financiera quiere desarrollar un modelo de clasificación para predecir si un préstamo registrará incumplimiento durante los 12 meses posteriores a su otorgamiento.
>
> Las variables disponibles son:
>
> - ID_Cliente: identificador único.
> - Edad: edad al solicitar el préstamo.
> - IngresoMensual: ingreso declarado al solicitarlo.
> - MontoPrestamo: importe otorgado.
> - AntiguedadLaboral: años de antigüedad laboral.
> - HistorialAtrasos: cantidad de atrasos anteriores al otorgamiento.
> - PorcentajeEndeudamiento: porcentaje de ingresos comprometidos al solicitar el préstamo.
> - Incumplimiento: 0 si no incumplió y 1 si incumplió durante los siguientes 12 meses.
> - FechaIncumplimiento: fecha del incumplimiento.
> - MontoRecuperado: importe recuperado después del incumplimiento.
>
> Analizá las variables y presentá una tabla indicando:
>
> 1. Nombre de la variable.
> 2. Clasificación: Feature, Label o Descartar.
> 3. Justificación.
>
> Identificá posibles problemas de Data Leakage.
>
> No entrenes ningún modelo. El objetivo es comprender la selección de variables.

---

## Paso 4. Comparar los resultados

Compará las recomendaciones de Copilot con tus respuestas iniciales.

Prestá especial atención a:

- La identificación de la variable objetivo.
- La selección de características disponibles antes del otorgamiento.
- La exclusión de identificadores sin significado predictivo justificado.
- La identificación de información posterior al incumplimiento.

### Preguntas de análisis

- ¿Copilot identificó correctamente el label?
- ¿Qué variables recomendó utilizar como features?
- ¿Qué variables recomendó descartar?
- ¿Identificó correctamente los posibles casos de Data Leakage?
- ¿Coincidís con todas sus recomendaciones?

---

## Paso 5. Reflexión final

Considerá la siguiente situación:

Un modelo entrenado utilizando `FechaIncumplimiento` obtiene una precisión extraordinariamente elevada.

Sin embargo, esa fecha solamente se conoce después de que ocurre el incumplimiento.

**¿Podríamos utilizar ese modelo para anticipar incumplimientos antes de que ocurran?**

La respuesta es no.

El modelo estaría utilizando información futura que no estaría disponible cuando necesitamos realizar la predicción.

Esto constituye un ejemplo de **Data Leakage**.

Un modelo puede obtener métricas excelentes y, sin embargo, resultar inútil para el problema que queremos resolver.

---

## Conclusiones

Antes de entrenar un modelo de Machine Learning debemos comprender qué queremos predecir y qué información podemos utilizar.

No todas las columnas de un dataset deben convertirse automáticamente en features.

La selección requiere considerar:

- El objetivo del modelo.
- El significado de las variables.
- El momento en que la información está disponible.
- La calidad de los datos.
- La posibilidad de fuga de información.

**Un modelo no debe aprender utilizando información que no estará disponible cuando tenga que realizar predicciones reales.**

La inteligencia artificial puede ayudarnos a identificar variables y detectar problemas, pero las decisiones deben validarse utilizando conocimiento del negocio y criterio profesional.
