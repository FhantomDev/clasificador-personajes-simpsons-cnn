# Clasificación de Personajes de Los Simpsons con CNN

Este proyecto implementa un modelo de Deep Learning para clasificar personajes de la serie *Los Simpsons* utilizando Redes Neuronales Convolucionales (CNN).

## 🎯 Objetivo del Proyecto
El objetivo principal es desarrollar y entrenar un modelo robusto capaz de identificar 18 personajes diferentes utilizando el dataset "The Simpsons Characters Data" de Kaggle.

## 🏗️ Arquitectura del Modelo
El modelo fue construido utilizando **TensorFlow/Keras** con la siguiente arquitectura:
*   **4 Capas Convolucionales**: Uso de filtros de 3x3 y activación ReLU para extraer características espaciales.
*   **MaxPooling**: Aplicado tras cada convolución para reducir la dimensionalidad y controlar el sobreajuste.
*   **Dropout**: Implementado estratégicamente (de 0.25 a 0.4) para evitar la codependencia entre neuronas.
*   **Capas Densas**: Una capa totalmente conectada de 256 neuronas seguida de una capa de salida Softmax para las 18 clases.

## 🚀 Entrenamiento y Resultados
*   **Optimizador**: Adam (Learning Rate: 0.001)
*   **Función de Pérdida**: Categorical Cross-entropy
*   **Desempeño**:
    *   **Precisión en Entrenamiento (Accuracy)**: ~94%
    *   **Precisión en Validación**: ~91%
*   El proyecto incluye una evaluación detallada mediante matrices de confusión y visualización de predicciones sobre el conjunto de test.

## 🛠️ Tecnologías Utilizadas
*   **Framework**: TensorFlow / Keras
*   **Procesamiento de Imágenes**: OpenCV
*   **Análisis de Datos**: Pandas, NumPy
*   **Visualización**: Matplotlib, Seaborn
*   **Entorno**: Google Colab / Jupyter Notebooks
