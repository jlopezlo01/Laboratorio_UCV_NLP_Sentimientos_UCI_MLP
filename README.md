# Análisis de sentimientos con NLP clásico y MLP

## Consigna

La práctica pide clasificar comentarios en inglés como negativos (0) o positivos (1) con el dataset Sentiment Labelled Sentences de UCI. El flujo usa limpieza básica, TF-IDF y un perceptrón multicapa. El notebook prueba UCI y contiene un conjunto de respaldo pequeño; si se activa ese respaldo, hay que identificarlo claramente y no presentar sus resultados como equivalentes a los del dataset UCI.

## Entregables de la guía

- Notebook ejecutado y repo GitHub.
- Exploración del corpus, distribución de clases y forma TF-IDF.
- Accuracy, precision, recall, F1 y matriz de confusión.
- Tabla de errores y comparación de las arquitecturas `(16,)`, `(64, 32)` y `(128, 64, 32)`.
- Diez comentarios escritos por el estudiante, al menos tres errores comentados, respuestas a las diez preguntas y conclusión de máximo diez líneas.

## Ejecución

Abrir `Laboratorio_UCV_NLP_Sentimientos_UCI_MLP.ipynb` en Google Colab, usar CPU, ejecutar todas las celdas y guardar una copia con las salidas. Las dependencias de esta práctica están en `requirements.txt`; no combinarlas con las del traductor o el churn.

La ejecución efectuada usó el corpus UCI real: 2,748 opiniones (1,362 negativas y 1,386 positivas), con 1,923 para entrenamiento y 825 para prueba. El MLP `(64, 32)` obtuvo accuracy 0.7891, precision 0.7630, recall 0.8438 y F1 0.8014. En las tres arquitecturas comparadas, `(16,)` obtuvo F1 0.7906 y `(128, 64, 32)` obtuvo F1 0.7741; la red más grande no mejoró el equilibrio precision/recall. La comparación completa está en [results/model_comparison.csv](results/model_comparison.csv).

Tres errores observados en la partición de prueba:

- `i advise you to look out for it`: positiva clasificada como negativa; es una expresión idiomática de recomendación sin adjetivos positivos claros.
- `doesn t do the job`: negativa clasificada como positiva; la limpieza separó la contracción `doesn't`, lo que debilita la señal de negación.
- `con spotty service`: negativa clasificada como positiva; una frase breve y ambigua puede contener señales mixtas.

Se ampliaron las pruebas de comentarios nuevos a diez. La primera versión local contiene las respuestas conceptuales; la ejecución guardada en Colab contiene métricas, matriz, comparación y tabla de errores.
