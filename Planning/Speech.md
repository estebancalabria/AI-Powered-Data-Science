# Apoyo para el instructor

Notas breves para mantener un mensaje coherente durante la capacitación; no constituyen un discurso para leer literalmente.

## Mensaje central del curso

- La IA puede acelerar y apoyar el trabajo de ciencia de datos, pero la calidad del resultado depende de preguntas, datos, métodos y validación.
- El objetivo es aplicar el proceso de ciencia de datos con asistencia de IA, no delegar el criterio profesional ni aprender programación desde cero.
- El valor surge al conectar evidencia analítica con una decisión de negocio responsable.

## Ideas principales para comunicar

- Empezar por el problema y el contexto, no por el algoritmo.
- Comprender qué representa cada variable, quién está incluido y qué limitaciones tiene el dataset.
- EDA sirve para conocer y cuestionar los datos; Machine Learning aborda tareas predictivas o de estructura.
- Las métricas son evidencia sobre un objetivo definido, no garantías de resultados futuros.
- Correlación no demuestra causalidad; una anomalía no demuestra fraude.
- La IA puede sugerir análisis y explicar conceptos, pero cada sugerencia necesita comprobación.

## Conceptos que deben enfatizarse

- Formular buenas preguntas antes de solicitar análisis.
- Revisar fuente, definiciones, cobertura, calidad y permisos de los datos.
- Seleccionar técnicas y métricas según la pregunta y las consecuencias de error.
- Inspeccionar el código generado cuando sea visible y conservar scripts Python cuando sea posible.
- Documentar datos, transformaciones, supuestos, versiones, métricas y decisiones para favorecer reproducibilidad.
- Validar resultados con métodos apropiados y conocimiento del dominio antes de comunicar o actuar.

## Frases clave sobre el papel de la IA

- «La IA propone y acelera; el profesional contextualiza y valida».
- «Una respuesta convincente no demuestra que el cálculo se haya ejecutado sobre los datos».
- «Preguntemos qué datos y qué pasos sustentan este resultado».
- «La herramienta ayuda a explorar opciones; la técnica se elige por el problema».
- «Si el código está disponible, debemos poder inspeccionarlo y explicar sus supuestos».

## Limitaciones de los LLM y del Agente Analista

- Un LLM puede generar afirmaciones plausibles pero incorrectas; fluidez no equivale a evidencia.
- La interacción en lenguaje natural no garantiza que un cálculo se haya ejecutado o que el archivo correcto se haya usado.
- Las capacidades visibles del Agente Analista dependen de licencia, versión, configuración, políticas, formatos y datos habilitados.
- No prometer ejecución de Python, acceso a bibliotecas específicas ni opciones para exportar código sin comprobarlas en el entorno.
- Evitar datos financieros sensibles o restringidos salvo que el entorno y su uso estén expresamente aprobados por la institución.

## Criterio profesional, reproducibilidad y validación

- Revisar resultados inesperados, tamaños de muestra, filtros, unidades, faltantes y transformaciones.
- Confirmar que la separación entre entrenamiento y prueba sea correcta y que no exista fuga de información.
- Diferenciar incertidumbre y limitaciones de conclusiones firmes.
- Contrastar recomendaciones con políticas, procesos y especialistas responsables.
- Cuando sea posible, conservar el código y los datos de entrada aprobados, registrar parámetros y documentar cambios; repetir un análisis requiere también controlar versiones y contexto.
