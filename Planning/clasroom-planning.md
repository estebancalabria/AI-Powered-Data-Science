| Módulo | Título | Duración |
|---|---|---:|
| 0100 | Introducción a Ciencia de Datos | 30 minutos |
| 0200 | Ciencia de Datos con Agentes de IA | 50 minutos |
| 0300 | Análisis Exploratorio de Datos | 70 minutos |
| 0400 | Machine Learning | 60 minutos |
| 0500 | Clasificación | 60 minutos |
| 0600 | Regresión | 50 minutos |
| 0700 | Detección de Anomalías | 45 minutos |
| 0800 | Limpieza y Calidad de Datos | 55 minutos |
| 0900 | Toma de Decisiones | 60 minutos |

# Planificación de clase

Plan de referencia para una capacitación en vivo de **8 horas (480 minutos)**. Los bloques siguen el orden pedagógico del curso y utilizan duraciones amplias, sin subdividir las actividades en intervalos breves. Las actividades son previstas.

## 0100 - Introducción a Ciencia de Datos (30 minutos)

- **Objetivo didáctico:** establecer un lenguaje común sobre el proceso de ciencia de datos y relacionarlo con preguntas de negocio.
- **Mensaje conceptual del instructor:** el análisis parte del problema y del contexto; EDA y Machine Learning responden propósitos diferentes.
- **Actividad prevista:** discusión guiada de tipos de preguntas y de qué evidencia permitiría responderlas.
- **Dataset propuesto:** no se requiere un dataset específico en este bloque.
- **Instrucciones operativas:** recoger ejemplos de problemas del grupo sin compartir información sensible; clasificarlos como preguntas descriptivas, predictivas u otras.
- **Observaciones para el instructor:** conectar con experiencia previa en estadística y análisis; aclarar que no toda pregunta necesita un modelo.

## 0200 - Ciencia de Datos con Agentes de IA (50 minutos)

- **Objetivo didáctico:** entender dónde puede asistir la IA y cómo diferenciar una respuesta generada de un análisis basado en datos.
- **Mensaje conceptual del instructor:** la herramienta puede asistir, pero la evidencia, los pasos y las limitaciones deben poder revisarse.
- **Actividad prevista:** demostración guiada de preguntas exploratorias sobre un dataset de práctica, condicionada a capacidades previamente comprobadas.
- **Dataset propuesto:** dataset de práctica aprobado; no se define ni incorpora todavía.
- **Instrucciones operativas:** confirmar antes de clase acceso, licencia, políticas y funciones del Agente Analista; utilizar solo datos permitidos. Mostrar únicamente funciones verificadas y revisar código si la experiencia lo expone.
- **Observaciones para el instructor:** no prometer disponibilidad de Python, bibliotecas ni exportación de código; disponer de una explicación conceptual alternativa si una función no está habilitada.

## 0300 - Análisis Exploratorio de Datos (70 minutos)

- **Objetivo didáctico:** leer resúmenes y visualizaciones para conocer estructura, distribuciones y relaciones.
- **Mensaje conceptual del instructor:** una observación exploratoria genera preguntas; correlación no basta para demostrar causalidad.
- **Actividad prevista:** demostración de inspección de variables, estadísticas descriptivas y visualizaciones; interpretación colectiva de patrones.
- **Dataset propuesto:** Titanic, pendiente de incorporarse desde una fuente aprobada.
- **Instrucciones operativas:** preparar con antelación una copia autorizada del dataset y verificar columnas, procedencia y formato. Si no está disponible, explicar el flujo con un ejemplo conceptual, sin inventar resultados.
- **Observaciones para el instructor:** diferenciar hallazgos descriptivos de explicaciones; discutir cómo valores extremos o faltantes afectan resúmenes.

## 0400 - Machine Learning (60 minutos)

- **Objetivo didáctico:** comprender el flujo de ML y los conceptos de objetivo, features, entrenamiento, prueba y evaluación.
- **Mensaje conceptual del instructor:** el desempeño debe estimarse con datos no usados para entrenar; la calidad de la preparación afecta la validez.
- **Actividad prevista:** seguir el ciclo de una tarea supervisada y contrastarlo con una exploración sin objetivo predictivo.
- **Dataset propuesto:** Titanic como referencia posterior para clasificación; no es necesario un dataset adicional en este bloque.
- **Instrucciones operativas:** dibujar el flujo de datos y marcar dónde se separan conjuntos; posponer el detalle de limpieza para el módulo 0800.
- **Observaciones para el instructor:** explicar sobreajuste y fuga de información sin convertir la introducción en un curso de programación.

## 0500 - Clasificación (60 minutos)

- **Objetivo didáctico:** interpretar clasificación binaria y sus métricas con el caso de supervivencia.
- **Mensaje conceptual del instructor:** elegir una métrica exige considerar clases, umbral y consecuencias de falsos positivos y falsos negativos.
- **Actividad prevista:** examinar cómo leer una matriz de confusión y comparar accuracy, precision y recall.
- **Dataset propuesto:** Titanic, como dataset principal del caso, pendiente de aprobación e incorporación.
- **Instrucciones operativas:** verificar disponibilidad y definiciones de variables antes de la demostración; delimitar claramente el objetivo y la variable a predecir.
- **Observaciones para el instructor:** tratar el caso como ejercicio didáctico histórico; no extrapolar sus relaciones a decisiones actuales.

## 0600 - Regresión (50 minutos)

- **Objetivo didáctico:** distinguir predicción numérica y explicar MAE y RMSE en unidades del problema.
- **Mensaje conceptual del instructor:** el error tiene escala y consecuencias; una métrica agregada no describe todos los casos.
- **Actividad prevista:** interpretar predicciones hipotéticas y discutir el significado de errores absolutos y errores grandes.
- **Dataset propuesto:** datos bancarios sintéticos para una variable numérica aún por definir y generar posteriormente.
- **Instrucciones operativas:** no presentar un dataset ni resultados inexistentes; al desarrollar el material, definir variable, unidades, población y uso previsto.
- **Observaciones para el instructor:** enfatizar que una predicción estimada no es certeza ni relación causal.

## 0700 - Detección de Anomalías (45 minutos)

- **Objetivo didáctico:** introducir reglas estadísticas y límites de las alertas de comportamientos inusuales.
- **Mensaje conceptual del instructor:** una anomalía es una señal contextual para revisar; no significa necesariamente fraude.
- **Actividad prevista:** razonar sobre distribuciones, Z-score, IQR y posibles falsos positivos en transacciones.
- **Dataset propuesto:** transacciones bancarias de ejemplo, idealmente sintéticas y todavía no creadas.
- **Instrucciones operativas:** usar únicamente datos autorizados; no clasificar transacciones reales ni atribuir fraude a observaciones marcadas por una regla.
- **Observaciones para el instructor:** explicar cómo cambia la referencia por segmento y período, y quién debe revisar una alerta.

## 0800 - Limpieza y Calidad de Datos (55 minutos)

- **Objetivo didáctico:** diagnosticar problemas de calidad y entender cómo validar transformaciones.
- **Mensaje conceptual del instructor:** limpiar no es borrar todo lo irregular; cada cambio debe tener justificación y comprobarse.
- **Actividad prevista:** revisar categorías de problemas —faltantes, duplicados, tipos, formatos y valores inválidos— y debatir su posible impacto en un análisis.
- **Dataset propuesto:** dataset de práctica aprobado con incidencias verificadas al momento de preparar la práctica; todavía no se proporciona.
- **Instrucciones operativas:** documentar reglas antes de aplicar cambios; comparar conteos y distribuciones antes y después.
- **Observaciones para el instructor:** conectar preparación con riesgo de fuga en ML; separar anomalías legítimas de errores confirmados.

## 0900 - Toma de Decisiones (60 minutos)

- **Objetivo didáctico:** integrar formulación del problema, evaluación de datos, selección técnica e interpretación en una recomendación.
- **Mensaje conceptual del instructor:** la recomendación debe ser proporcional a la evidencia y validada por quienes conocen el contexto y asumen la decisión.
- **Actividad prevista:** actividad integradora en la que los participantes parten de un problema de negocio y usan IA para proponer análisis, técnicas y opciones de decisión; revisión crítica de supuestos y limitaciones.
- **Dataset propuesto:** datos aprobados que resulten adecuados al problema seleccionado; no se designa ni incorpora un dataset en esta etapa.
- **Instrucciones operativas:** acordar un problema no sensible, formular preguntas, identificar datos necesarios, justificar técnica, evaluar riesgos y comunicar una recomendación con incertidumbres.
- **Observaciones para el instructor:** cerrar retomando los principios del curso: buenas preguntas, comprensión de datos, validación, documentación y criterio profesional.

## Preparación transversal del instructor

- Confirmar acceso y capacidades disponibles en Microsoft 365 Copilot - Agente Analista antes de la sesión.
- No cargar datos financieros restringidos en servicios no aprobados.
- Verificar procedencia, licencias y permisos de cualquier dataset que se incorpore.
- Preparar una alternativa conceptual para demostraciones que dependan de funciones no habilitadas.
- Mantener separados los mensajes conceptuales y las instrucciones operativas en cada bloque.
