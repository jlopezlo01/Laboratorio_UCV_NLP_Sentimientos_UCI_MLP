# Análisis de sentimientos con NLP clásico y MLP

## Consigna

La práctica pide clasificar comentarios en inglés como negativos (0) o positivos (1) con el dataset Sentiment Labelled Sentences de UCI. El flujo usa limpieza básica, TF-IDF y un perceptrón multicapa. El notebook prueba UCI y contiene un conjunto de respaldo pequeño; si se activa ese respaldo, hay que identificarlo claramente y no presentar sus resultados como equivalentes a los del dataset UCI.

## Entregables de la guía

- Notebook ejecutado y repo GitHub.
- Exploración del corpus, distribución de clases y forma TF-IDF.
- Accuracy, precision, recall, F1 y matriz de confusión.
- Tabla de errores y comparación de las arquitecturas `(16,)`, `(64, 32)` y `(128, 64, 32)`.
- Diez comentarios escritos por el estudiante, al menos tres errores comentados, respuestas a las diez preguntas y conclusión de máximo diez líneas.



La ejecución efectuada usó el corpus UCI real: 2,748 opiniones (1,362 negativas y 1,386 positivas), con 1,923 para entrenamiento y 825 para prueba. El MLP `(64, 32)` obtuvo accuracy 0.7891, precision 0.7630, recall 0.8438 y F1 0.8014. En las tres arquitecturas comparadas, `(16,)` obtuvo F1 0.7906 y `(128, 64, 32)` obtuvo F1 0.7741; la red más grande no mejoró el equilibrio precision/recall. La comparación completa está en [results/model_comparison.csv](results/model_comparison.csv).

Tres errores observados en la partición de prueba:

- `i advise you to look out for it`: positiva clasificada como negativa; es una expresión idiomática de recomendación sin adjetivos positivos claros.
- `doesn t do the job`: negativa clasificada como positiva; la limpieza separó la contracción `doesn't`, lo que debilita la señal de negación.
- `con spotty service`: negativa clasificada como positiva; una frase breve y ambigua puede contener señales mixtas.

Se ampliaron las pruebas de comentarios nuevos a diez. La primera versión local contiene las respuestas conceptuales; la ejecución guardada en Colab contiene métricas, matriz, comparación y tabla de errores.

## Reto MIT: análisis y decisión de producción

La comparación de las arquitecturas está en la sección 21 del notebook; las predicciones de los 10 comentarios, en la sección 19; y los errores analizados, en la sección 20. Las respuestas a las preguntas están en la sección 25.

**Pregunta central: ¿usaría este modelo en producción?**  
No lo usaría para tomar decisiones automáticamente. Aunque el modelo `(64, 32)` obtuvo un F1-score de 0.8014, sus errores con negaciones y frases ambiguas muestran que puede clasificar mal opiniones. Lo usaría solo como apoyo para priorizar comentarios, con revisión humana y más evaluación de errores y sesgos.

## Conclusión

Se clasificaron 2,748 opiniones en inglés del dataset UCI mediante TF-IDF y un MLP.
La arquitectura `(64, 32)` obtuvo el mejor F1-score: 0.8014; `(16,)` alcanzó mayor accuracy: 0.7939.
El modelo reconoce patrones estadísticos, pero falla con negaciones y frases ambiguas.
No lo usaría como decisor automático; podría apoyar la clasificación con revisión humana.
El laboratorio muestra las limitaciones de TF-IDF y prepara el estudio de embeddings y Transformers.