# Predicción de Notas de Examen con Redes Neuronales

## 📋 Descripción del Proyecto

Este proyecto implementa un modelo de **regresión** utilizando **Redes Neuronales Artificiales (RNA)** para predecir el rendimiento académico de estudiantes (notas de exámenes) basándose en múltiples variables de entrada como hábitos de estudio, asistencia a clases, calidad del sueño y factores demográficos.

El proyecto forma parte de la actividad académica "Trabajando con redes neuronales y Deep Learning" del curso de Técnicas de Inteligencia Artificial.

## 🎯 Objetivo

Desarrollar un modelo predictivo capaz de estimar la **nota final de un examen** (`exam_score`) utilizando técnicas de Deep Learning con TensorFlow/Keras, y comparar su rendimiento con algoritmos tradicionales como Random Forest.

## 📊 Dataset

- **Nombre:** Exam Score Prediction Dataset
- **Fuente:** [Kaggle - Kundan Bedmutha](https://www.kaggle.com/datasets/kundanbedmutha/exam-score-prediction-dataset)
- **Instancias:** 20,000 estudiantes
- **Variables de entrada:** 11 atributos
  - Demográficas: `age`, `gender`, `course`
  - Académicas: `study_hours`, `class_attendance`, `study_method`, `exam_difficulty`
  - Bienestar: `sleep_hours`, `sleep_quality`
  - Recursos: `internet_access`, `facility_rating`
- **Variable objetivo:** `exam_score` (0-100 puntos)

## 🔧 Tecnologías Utilizadas

- **Python 3.9+**
- **TensorFlow/Keras** - Para la implementación de la red neuronal
- **scikit-learn** - Para preprocesamiento y modelos alternativos (Random Forest)
- **pandas & numpy** - Manipulación de datos
- **matplotlib & seaborn** - Visualización de datos
- **kagglehub** - Descarga automática del dataset

## 🏗️ Arquitectura del Modelo

### Red Neuronal
- **Capa de entrada:** 20 características (tras preprocesamiento con One-Hot Encoding)
- **Capa oculta 1:** 64 neuronas con activación ReLU
- **Capa oculta 2:** 32 neuronas con activación ReLU
- **Capa de salida:** 1 neurona con activación lineal (regresión)
- **Optimizador:** Adam
- **Función de pérdida:** Mean Squared Error (MSE)
- **Métricas:** Mean Absolute Error (MAE)

### Modelo Alternativo
- **Random Forest Regressor** con diferentes configuraciones de hiperparámetros

## 📈 Resultados

### Red Neuronal
- **R² Score:** 0.719 (71.9% de varianza explicada)
- **RMSE:** 10.05 puntos
- **MAE:** 8.08 puntos

### Random Forest
- **R² Score:** 0.693 (69.3% de varianza explicada)
- **RMSE:** 10.48 puntos

La **Red Neuronal** obtuvo un mejor rendimiento, capturando relaciones no lineales complejas entre las variables de entrada y la nota final.

## 🚀 Instalación y Uso

1. **Clonar el repositorio:**
```bash
git clone <url-del-repositorio>
cd Regresion
```

2. **Instalar dependencias:**
```bash
pip install kagglehub pandas numpy matplotlib seaborn scikit-learn tensorflow
```

3. **Ejecutar el notebook:**
```bash
jupyter notebook prediccion_notas_examen_redes_neuronales.ipynb
```

El notebook incluye instalación automática de paquetes y descarga del dataset directamente desde Kaggle.

## 📁 Estructura del Proyecto

```
Regresion/
├── prediccion_notas_examen_redes_neuronales.ipynb  # Notebook principal
└── README.md                                        # Este archivo
```

## 📝 Contenido del Notebook

1. **Instalación de librerías**
2. **Carga y exploración del dataset (EDA)**
3. **Preprocesamiento de datos**
   - Escalado de variables numéricas
   - Codificación ordinal y one-hot de variables categóricas
4. **División train/test (80/20)**
5. **Construcción y entrenamiento de la Red Neuronal**
6. **Evaluación del modelo**
7. **Implementación de modelo alternativo (Random Forest)**
8. **Comparación de resultados**
9. **Análisis y discusión de resultados**

## 👤 Autor

**Jesús del Moral Gómez**

Proyecto académico - Técnicas de Inteligencia Artificial

Fecha: Enero 2026

## 📄 Licencia

Este proyecto es parte de un trabajo académico. El dataset utilizado pertenece a su autor original en Kaggle.
