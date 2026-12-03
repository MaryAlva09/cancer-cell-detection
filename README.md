# Detección de cáncer de mama mediante redes neuronales convolucionales (CNN)

## Descripción del proyecto

Este proyecto tiene como objetivo desarrollar un modelo de aprendizaje profundo (Deep Learning) capaz de clasificar imágenes histopatológicas de tejido mamario en dos categorías: benignas y malignas, mediante redes neuronales convolucionales (CNN).

El proyecto comprende desde el análisis exploratorio de los datos hasta el entrenamiento, evaluación y optimización del modelo.

## Objetivos

- Desarrollar una red neuronal convolucional para la clasificación binaria de imágenes histopatológicas.
- Analizar y preparar un conjunto de datos médicos.
- Evitar la fuga de datos mediante la separación de imágenes por paciente.
- Implementar técnicas para manejar el desbalance de clases.
- Evaluar el rendimiento del modelo mediante métricas de clasificación.
- Comparar diferentes arquitecturas de redes neuronales.

## Conjunto de datos

Se utiliza el conjunto de datos **BreakHis (Breast Cancer Histopathological Database)**, compuesto por imágenes microscópicas de tejido mamario.

Para la primera versión del proyecto se utilizan imágenes con un aumento microscópico de 40X.

### Distribución de los datos

| Clasificación | Imágenes | Pacientes | Porcentaje de imágenes |
|---|---:|---:|---:|
| Benigno | 625 | 24 | 31.3% |
| Maligno | 1370 | 58 | 68.7% |
| **Total** | **1995** | **82** | **100%** |

El conjunto de datos presenta un desbalance de clases que se tendrá en cuenta durante el entrenamiento del modelo.

### Fuente de los datos

[BreakHis - Breast Cancer Histopathological Dataset (Kaggle)](https://www.kaggle.com/datasets/waseemalastal/breakhis-breast-cancer-histopathological-dataset)

El conjunto de datos no se incluye en este repositorio. Debe descargarse desde su fuente original.

## Tecnologías utilizadas

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Git y GitHub

## Metodología

El desarrollo del proyecto se divide en las siguientes etapas:

1. Adquisición del conjunto de datos.
2. Análisis exploratorio de datos (EDA).
3. Identificación de pacientes.
4. División del conjunto de datos por paciente.
5. Preprocesamiento y normalización de imágenes.
6. Construcción de la red neuronal convolucional.
7. Entrenamiento del modelo.
8. Evaluación del rendimiento.
9. Predicción de nuevas imágenes.
10. Optimización mediante aprendizaje por transferencia (Transfer Learning).

## Preparación de los datos

Las imágenes serán redimensionadas a 224 × 224 píxeles, conservando sus tres canales de color RGB.

La división del conjunto de datos se realizará por paciente, evitando que las imágenes de un mismo paciente aparezcan en diferentes conjuntos.

| Conjunto | Proporción objetivo |
|---|---:|
| Entrenamiento | 70% |
| Validación | 15% |
| Prueba | 15% |

Esta metodología busca evitar la fuga de datos (Data Leakage) y obtener una evaluación más confiable del modelo.

## Métricas de evaluación

Para evaluar el rendimiento de la red neuronal se utilizarán las siguientes métricas:

- Exactitud (Accuracy).
- Precisión (Precision).
- Sensibilidad (Recall).
- Especificidad (Specificity).
- F1-Score.
- Matriz de confusión.
- Curva ROC y AUC.

Se prestará especial atención a los falsos negativos, es decir, imágenes malignas clasificadas incorrectamente como benignas.

## Estructura del proyecto

- **red.ipynb:** Libreta Jupyter que contiene el desarrollo del proyecto.
- **data/binary_40X/benign/:** Imágenes benignas.
- **data/binary_40X/malignant/:** Imágenes malignas.
- **requirements.txt:** Dependencias del proyecto.
- **.gitignore:** Configuración de archivos excluidos del repositorio.
- **README.md:** Documentación general del proyecto.

## Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/MaryAlva09/cancer-cell-detection.git
cd cancer-cell-detection
```

### 2. Crear un entorno virtual

```bash
python -m venv .venv
```

### 3. Activar el entorno virtual en Windows

```bash
.venv\Scripts\activate
```

### 4. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 5. Descargar el conjunto de datos

Descargar el dataset BreakHis desde Kaggle y colocar las imágenes correspondientes al aumento 40X dentro de `data/binary_40X/`, separadas en las carpetas `benign` y `malignant`.

### 6. Ejecutar el proyecto

```bash
jupyter notebook
```

Abrir la libreta `red.ipynb` y ejecutar las celdas en orden.

## Estado del proyecto

**Actualmente en desarrollo.**

- [x] Adquisición del conjunto de datos.
- [x] Análisis exploratorio de datos.
- [x] Visualización de imágenes.
- [x] Identificación de pacientes.
- [ ] División de datos por paciente.
- [ ] Preprocesamiento y normalización.
- [ ] Construcción de la CNN.
- [ ] Entrenamiento del modelo.
- [ ] Evaluación de resultados.
- [ ] Predicción de nuevas imágenes.
- [ ] Implementación de Transfer Learning.
- [ ] Comparación de modelos.
- [ ] Documentación de resultados finales.

## Mejoras futuras

- Incorporar imágenes con aumentos de 100X, 200X y 400X.
- Implementar clasificación multiclase de subtipos tumorales.
- Evaluar arquitecturas como ResNet, MobileNet y EfficientNet.
- Implementar Grad-CAM para visualizar las regiones de las imágenes que influyen en las predicciones.
- Desarrollar una interfaz web para realizar predicciones.
- Optimizar el rendimiento del modelo.

## Consideraciones éticas

Este proyecto se desarrolla exclusivamente con fines educativos, de investigación y demostración de habilidades en inteligencia artificial.

El modelo no cuenta con validación clínica y no debe utilizarse como herramienta de diagnóstico médico ni sustituir la evaluación de un profesional de la salud.

## Autora

**Mariana Álvarez**

Ingeniera en Tecnologías de la Información.

GitHub: [MaryAlva09](https://github.com/MaryAlva09)