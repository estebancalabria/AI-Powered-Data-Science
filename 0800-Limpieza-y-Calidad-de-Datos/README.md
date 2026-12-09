# Limpieza y Calidad de Datos

## Objetivos de aprendizaje

- Diagnosticar dimensiones comunes de calidad antes de transformar los datos.
- Reconocer faltantes, duplicados, tipos erróneos, formatos inconsistentes y valores inválidos.
- Explicar cómo la preparación afecta el análisis y el desempeño de Machine Learning.
- Validar las transformaciones y documentar su alcance.

## Conceptos principales

La calidad de datos es su aptitud para un uso concreto, no una propiedad abstracta que se resuelve con una única limpieza. Los problemas deben detectarse en relación con definiciones de negocio, origen, período y población. Una transformación puede corregir una inconsistencia o introducir sesgo si elimina, imputa o modifica observaciones sin justificación.

## Desarrollo de contenidos

- **Diagnóstico:** inspeccionar estructura, tipos, rangos, unicidad, completitud y coherencia entre campos. Registrar el problema, su posible causa y el impacto analítico.
- **Valores faltantes:** determinar si la ausencia tiene significado y evaluar patrones de faltantes. Eliminar o imputar valores son decisiones metodológicas que pueden alterar la distribución.
- **Duplicados:** diferenciar duplicaciones técnicas de registros repetidos legítimos. La clave y la regla de unicidad deben definirse con el contexto.
- **Tipos y formatos:** fechas, cantidades y categorías pueden almacenarse de forma incompatible. Normalizar formatos requiere preservar unidades, zonas horarias y convenciones relevantes.
- **Valores inválidos:** revisar dominios permitidos, reglas entre columnas y límites plausibles con las personas responsables de los datos.
- **Transformaciones y features:** registrar operaciones como codificación, escalado o creación de variables; ajustarlas usando solo los datos correspondientes al entrenamiento para evitar fuga en la evaluación.
- **Validación:** comparar antes y después, comprobar invariantes, conteos y distribuciones, y conservar una traza de las decisiones.

## Aplicación de IA

La IA puede señalar anomalías estructurales y sugerir transformaciones, pero no conoce necesariamente las reglas institucionales ni el significado de cada campo. Revisar cada recomendación, medir qué registros afecta y validar que las transformaciones conservan la semántica. En Machine Learning, una preparación deficiente puede producir métricas engañosas o predicciones menos fiables.

## Laboratorios

Las prácticas se incorporarán posteriormente. Esta sección no describe ejercicios ni resultados de ejecución.

## Conceptos clave

**Calidad de datos**, **faltantes**, **duplicados**, **dominio válido**, **transformación**, **feature**, **fuga de información** y **validación**.
