# Detección de Anomalías

## Objetivos de aprendizaje

- Explicar qué se considera una anomalía y cómo depende del contexto.
- Distinguir anomalías de valores atípicos puramente estadísticos.
- Describir enfoques iniciales con Z-score e IQR.
- Considerar falsos positivos al interpretar alertas sobre transacciones.

## Conceptos principales

Una anomalía es una observación o comportamiento que se aparta de un patrón esperado bajo un criterio explícito. Un valor atípico es extremo respecto de una distribución o resumen estadístico; puede ser una anomalía relevante, un error de datos o un caso válido poco frecuente. Por tanto, una anomalía estadística no implica necesariamente fraude ni una conducta indebida.

## Desarrollo de contenidos

- **Distribución y contexto:** el patrón de referencia depende de la variable, población, período y unidad de análisis. Una misma cantidad puede ser habitual para un grupo e inusual para otro.
- **Z-score:** expresa cuántas desviaciones estándar separan un valor de la media, bajo una escala estandarizada. Su interpretación puede ser inadecuada si la distribución es asimétrica o está muy influida por extremos.
- **Rango intercuartílico (IQR):** es la diferencia entre el tercer y el primer cuartil. Las reglas basadas en múltiplos del IQR señalan candidatos a valores atípicos; no constituyen una prueba de anomalía o fraude.
- **Falsos positivos:** observaciones señaladas que no representan el evento de interés. Un umbral más sensible puede detectar más casos, pero también aumentar revisiones innecesarias.
- **Caso propuesto:** explorar transacciones bancarias inusuales. El ejemplo deberá utilizar datos aprobados, y cualquier alerta se tratará como señal para revisión, nunca como conclusión automática.

## Aplicación de IA

La IA puede ayudar a describir patrones, comparar segmentos y explicar observaciones marcadas por reglas estadísticas. Hay que validar el período de referencia, la segmentación, las transformaciones y los umbrales, así como evaluar falsos positivos y falsos negativos. La interpretación final corresponde a especialistas y procesos autorizados.

## Laboratorios

Las prácticas se incorporarán posteriormente. La detección de transacciones inusuales es un caso propuesto; no se incluyen datos ni resultados de ejecución.

## Conceptos clave

**Anomalía**, **valor atípico**, **distribución**, **Z-score**, **IQR**, **umbral**, **falso positivo** y **revisión profesional**.
