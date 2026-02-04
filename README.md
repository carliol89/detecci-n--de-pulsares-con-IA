
Pulsar Star Classification using Machine Learning (HTRU2 Dataset)
Scientific Context: What is a Pulsar?
A pulsar is a highly magnetized, rotating neutron star—the remnant of a massive star that has undergone a supernova explosion. They emit beams of electromagnetic radiation from their magnetic poles. Because these beams rotate, we observe them as pulses of radio waves at extremely regular intervals, similar to a cosmic lighthouse.
The Research Challenge
In modern radio astronomy, identifying pulsars is a "needle in a haystack" problem. High-resolution surveys generate massive amounts of data, where the vast majority of signals are actually Radio Frequency Interference (RFI) from human activity or cosmic noise.
About the HTRU2 Dataset
This project utilizes the HTRU2 (High Time Resolution Universe Survey) dataset from the UCI Machine Learning Repository.
Samples: 17,898 total candidates.
Class Imbalance: Only 1,639 are confirmed pulsars (approx. 9%), making this a challenging classification task.
Features: The dataset includes 8 continuous variables derived from the Integrated Intensity Profile and the DM-SNR Curve (Dispersion Measure - Signal to Noise Ratio), using statistical moments such as Mean, Standard Deviation, Skewness, and Kurtosis.
Technical Objective
To develop a robust classification model capable of handling class imbalance to accurately identify pulsar candidates while minimizing False Negatives, ensuring that potential scientific discoveries are not discarded as noise.
¿Por qué esto se ve bien en tu CV?
Usa términos como "Neutron star", "Supernova" y "Dispersion Measure", lo que reafirma que no eres un programador cualquiera, sino un físico que sabe manejar datos científicos.
Menciona el "Class Imbalance", lo cual es un concepto técnico de Machine Learning muy valorado.
Tip adicional: Si usaste alguna técnica específica para el desbalance (como SMOTE o Random Oversampling), asegúrate de añadir una sección llamada ## Methodology para explicarlo.
¿Te gustaría que te ayude con el código en Python para generar una gráfica de Matriz de Confusión que se vea elegante para este proyecto?
Un proyecto de machine learning y deep learning para detectar y clasificar estrellas de neutrones tipo pulsares a partir de datos crudos de radiofrecuencia . Este repositorio incluye enfoques de Regresión Logística, Máquinas de Vectores de soporte,  Bosques Aleatorios y una Red Neuronal Simple.
Características

    Canal de procesamiento para limpiar y normalizar datos de pulso

    Modelos de machine learning: Regresión Logística, SVM, Bosques Aleatorios

    Modelo de deep learning: Red Neuronal Simple

    Evaluación de desempeño con métricas de accuracy y desviación estándar

    Ejemplos de scripts para entrenamiento, evaluación e inferencia

   Resultados

Las siguientes métricas de accuracy (media ± desviación estándar) reflejan el desempeño de cada enfoque:
Modelo	Accuracy
Regresión Logística	96.14 % (± 0.59 %)
SVM	96.90 % (± 0.45 %)
Bosque Aleatorio	97.83 % (± 0.27 %)
Red Neuronal Simple	98.06 %


 fuente de los datos:
 
 data: https://archive.ics.uci.edu/ml/datasets/HTRU2
 




