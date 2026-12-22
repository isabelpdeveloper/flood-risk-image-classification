# Clasificación del riesgo de inundaciones mediante inteligencia artificial

![Python](https://img.shields.io/badge/Python-3.12-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Aprendizaje%20profundo-orange)
![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-yellow)

## Descripción del proyecto

Proyecto de visión artificial centrado en la clasificación del riesgo de inundaciones mediante imágenes de vigilancia fluvial.

Inspirado en el impacto de los fenómenos meteorológicos extremos y las inundaciones provocadas por la DANA en Valencia, este proyecto explora el potencial de la inteligencia artificial como herramienta de apoyo a los sistemas de alerta temprana bajo diferentes condiciones meteorológicas y de iluminación.

El proyecto se desarrolla como parte del Curso de Especialización en Inteligencia Artificial y Big Data del IES Abastos.

## Objetivos

- Clasificar imágenes de vigilancia fluvial en tres categorías predefinidas.
- Explorar la aplicación del aprendizaje profundo a la monitorización del riesgo de inundaciones.
- Mejorar la robustez de los modelos ante condiciones nocturnas y de lluvia.
- Reducir la fuga de información entre los conjuntos de entrenamiento y evaluación.
- Comparar diferentes arquitecturas de redes neuronales e hiperparámetros.
- Priorizar el análisis de falsos negativos en la detección de situaciones de riesgo.

## Conjunto de datos

El conjunto de datos está compuesto por 8.100 imágenes, incluyendo fotografías originales y sintéticas.

| Conjunto de datos | Imágenes |
|---|---:|
| Imágenes originales de entrenamiento | 4.800 |
| Imágenes originales de prueba | 1.200 |
| Imágenes sintéticas | 2.100 |
| **Total** | **8.100** |

El conjunto de datos original contiene tres clases equilibradas: A, B y C.

### Datos sintéticos

Las imágenes sintéticas simulan diferentes condiciones ambientales:

| Transformación | Imágenes |
|---|---:|
| Condiciones nocturnas | 1.500 |
| Lluvia y condiciones nocturnas | 327 |
| Lluvia | 273 |

Estas transformaciones tienen como objetivo aumentar la diversidad del conjunto de entrenamiento y mejorar la capacidad de generalización de los modelos ante condiciones de visibilidad reducida.

## Preprocesamiento de los datos

El proceso de preparación de los datos incluye:

- Análisis exploratorio de datos (EDA).
- Detección de valores ausentes.
- Análisis de la distribución de clases.
- Muestreo aleatorio de imágenes.
- Conversión de imágenes a escala de grises.
- Redimensionamiento a 84 × 128 píxeles.
- Conversión de imágenes a arrays de NumPy.
- Normalización de píxeles del intervalo [0, 255] al intervalo [0, 1].
- Codificación numérica de etiquetas.
- División estratificada del conjunto de datos.
- Filtrado de imágenes sintéticas.
- Prevención de la fuga de información.

### Prevención de la fuga de información

Se identificaron 176 imágenes del conjunto de prueba marcadas como copias de imágenes de entrenamiento, que fueron excluidas del conjunto de prueba definitivo.

Las imágenes sintéticas se filtraron según sus imágenes de origen registradas para reducir el riesgo de fuga de información entre los conjuntos de entrenamiento, validación y calibración.

Es necesario realizar comprobaciones adicionales sobre la procedencia de las imágenes sintéticas y sus posibles dependencias temporales.

### Distribución final de los datos

| Subconjunto | Clase A | Clase B | Clase C | Total |
|---|---:|---:|---:|---:|
| Entrenamiento (originales) | 1.120 | 1.120 | 1.120 | 3.360 |
| Entrenamiento (candidatas sintéticas) | 479 | 481 | 498 | 1.458 |
| Validación | 240 | 240 | 240 | 720 |
| Calibración | 240 | 240 | 240 | 720 |
| Prueba | 280 | 400 | 344 | 1.024 |

Las imágenes sintéticas seleccionadas están pendientes de comprobaciones adicionales antes de incorporarse al entrenamiento de los modelos.

## Arquitecturas de redes neuronales previstas

La siguiente fase del proyecto se centrará en el desarrollo y la comparación de diferentes configuraciones de redes neuronales:

- Perceptrón multicapa (MLP).
- Redes neuronales convolucionales (CNN).
- Funciones de activación ReLU y sigmoide.
- Regularización mediante Dropout.
- Parada temprana (Early Stopping).
- Optimizadores SGD y Adam.
- Experimentación con hiperparámetros.
- Calibración de umbrales de alerta.

## Estrategia de evaluación

La evaluación prevista incluirá las siguientes métricas y técnicas:

- Exactitud (Accuracy).
- Precisión (Precision).
- Sensibilidad (Recall).
- F1-score.
- Matrices de confusión.
- Análisis de falsos positivos.
- Análisis de falsos negativos.

Se prestará especial atención a los falsos negativos debido a las posibles consecuencias de no identificar correctamente una situación de riesgo.

## Tecnologías utilizadas

| Tecnología | Finalidad |
|---|---|
| Python | Lenguaje de programación |
| Pandas | Análisis de datos |
| NumPy | Procesamiento numérico |
| Pillow | Procesamiento de imágenes |
| Matplotlib | Visualización de datos |
| Seaborn | Visualización estadística |
| Scikit-learn | División de datos y evaluación |
| TensorFlow | Aprendizaje profundo |
| Keras | Desarrollo de redes neuronales |
| JupyterLab | Entorno de desarrollo interactivo |

## Estructura del repositorio

```text
flood-risk-image-classification/
├── flood_risk_classification.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Instalación y ejecución

Clonar el repositorio e instalar las dependencias necesarias:

```bash
pip install -r requirements.txt
```

Iniciar JupyterLab:

```bash
jupyter lab
```

Abrir el notebook `flood_risk_classification.ipynb`.

### Requisitos del conjunto de datos

Las imágenes originales, los archivos de metadatos y el script de generación de imágenes sintéticas no se incluyen en este repositorio hasta verificar sus permisos de redistribución.

Estos archivos y directorios son necesarios para ejecutar completamente el proceso de preprocesamiento.

## Estado del proyecto

- [x] Análisis exploratorio de datos.
- [x] Análisis de la distribución de clases.
- [x] Preprocesamiento de imágenes.
- [x] Normalización de píxeles.
- [x] Codificación de etiquetas.
- [x] División estratificada de los datos.
- [x] Análisis de imágenes sintéticas.
- [x] Medidas iniciales de prevención de fuga de información.
- [ ] Verificación completa de la procedencia de las imágenes sintéticas.
- [ ] Implementación y entrenamiento del MLP.
- [ ] Experimentación con hiperparámetros.
- [ ] Implementación de redes neuronales convolucionales.
- [ ] Calibración de umbrales de alerta.
- [ ] Evaluación de los modelos.
- [ ] Comparación de resultados.
- [ ] Conclusiones finales.

## Limitaciones

Este proyecto se encuentra actualmente en desarrollo y tiene una finalidad educativa y de investigación.

El rendimiento de los modelos todavía no ha sido evaluado. Es necesario realizar validaciones adicionales, analizar posibles fugas de información temporales y efectuar pruebas bajo condiciones reales.

Este proyecto no pretende sustituir los sistemas oficiales de vigilancia de inundaciones ni los sistemas de alerta de emergencias.

## Autora

**Isabel Paredes**

Curso de Especialización en Inteligencia Artificial y Big Data — IES Abastos.

Valencia, España.
