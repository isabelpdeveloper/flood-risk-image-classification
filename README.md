\# Flood Risk Image Classification



!\[Python](https://img.shields.io/badge/Python-3.12-blue)

!\[TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange)

!\[Status](https://img.shields.io/badge/Status-Work%20in%20Progress-yellow)



\## Project Overview



Computer vision project focused on flood risk classification using river monitoring images.



Inspired by the impact of extreme weather events and flooding in Valencia, Spain, this project explores the potential of artificial intelligence to support early warning systems under different weather and lighting conditions.



The project is being developed as part of the Artificial Intelligence and Big Data specialization at IES Abastos.



\## Objectives



\- Classify river monitoring images into three predefined categories.

\- Explore the application of deep learning to flood risk monitoring.

\- Improve model robustness under nighttime and rainy conditions.

\- Reduce data leakage between training and evaluation datasets.

\- Compare neural network architectures and hyperparameters.

\- Prioritize the analysis of false negatives in risk detection.



\## Dataset



The dataset consists of 8,100 images, including original and synthetic photographs.



| Dataset | Images |

|---|---:|

| Original training images | 4,800 |

| Original test images | 1,200 |

| Synthetic images | 2,100 |

| Total | 8,100 |



The original dataset contains three balanced classes: A, B and C.



\### Synthetic Data



Synthetic images simulate different environmental conditions:



| Transformation | Images |

|---|---:|

| Nighttime | 1,500 |

| Rain and nighttime | 327 |

| Rain | 273 |



These transformations aim to increase the diversity of the training dataset and improve model robustness under challenging visibility conditions.



\## Data Preprocessing



The preprocessing pipeline includes:



\- Exploratory Data Analysis (EDA).

\- Missing value detection.

\- Class distribution analysis.

\- Random image sampling.

\- Grayscale conversion.

\- Image resizing to 84 × 128 pixels.

\- Conversion of images into NumPy arrays.

\- Pixel normalization from \[0, 255] to \[0, 1].

\- Numerical label encoding.

\- Stratified dataset splitting.

\- Synthetic image filtering.

\- Data leakage mitigation.



\### Data Leakage Mitigation



A total of 176 test images flagged as training copies were excluded from the final test subset.



Synthetic images were filtered according to their recorded source images to reduce the risk of information leakage between training, validation and calibration datasets.



Further verification of synthetic image provenance and temporal dependencies is required.



\### Final Dataset Preparation



| Subset | Class A | Class B | Class C | Total |

|---|---:|---:|---:|---:|

| Training (original) | 1,120 | 1,120 | 1,120 | 3,360 |

| Training (synthetic candidates) | 479 | 481 | 498 | 1,458 |

| Validation | 240 | 240 | 240 | 720 |

| Calibration | 240 | 240 | 240 | 720 |

| Test | 280 | 400 | 344 | 1,024 |



The selected synthetic images are pending further verification before being incorporated into model training.



\## Planned Model Architecture



The next stage of the project will focus on developing and comparing different neural network configurations:



\- Multilayer Perceptron (MLP).

\- Convolutional Neural Network (CNN).

\- ReLU and sigmoid activation functions.

\- Dropout regularization.

\- Early stopping.

\- SGD and Adam optimizers.

\- Hyperparameter experimentation.

\- Alarm threshold calibration.



\## Evaluation Strategy



The planned evaluation will include:



\- Accuracy.

\- Precision.

\- Recall.

\- F1-score.

\- Confusion matrices.

\- False positive analysis.

\- False negative analysis.



Particular attention will be given to false negatives due to the potential consequences of failing to identify hazardous situations.



\## Technologies



| Technology | Purpose |

|---|---|

| Python | Programming language |

| Pandas | Data analysis |

| NumPy | Numerical processing |

| Pillow | Image preprocessing |

| Matplotlib | Data visualization |

| Seaborn | Statistical visualization |

| Scikit-learn | Dataset splitting and evaluation |

| TensorFlow | Deep learning |

| Keras | Neural network development |

| JupyterLab | Interactive development |



\## Repository Structure



```text

flood-risk-image-classification/

├── flood\_risk\_classification.ipynb

├── requirements.txt

├── README.md

└── .gitignore

```



\## Installation



Clone the repository and install the required dependencies:



```bash

pip install -r requirements.txt

```



Launch JupyterLab:



```bash

jupyter lab

```



Open `flood\_risk\_classification.ipynb`.



\### Dataset Requirements



The original images, metadata files and synthetic image generation script are not included in this repository pending verification of redistribution permissions.



The notebook requires these files and folders to execute the complete preprocessing pipeline.



\## Project Roadmap



\- \[x] Exploratory Data Analysis

\- \[x] Class distribution analysis

\- \[x] Image preprocessing

\- \[x] Pixel normalization

\- \[x] Label encoding

\- \[x] Stratified dataset splitting

\- \[x] Synthetic image analysis

\- \[x] Initial data leakage mitigation

\- \[ ] Complete synthetic image provenance verification

\- \[ ] MLP implementation and training

\- \[ ] Hyperparameter experimentation

\- \[ ] CNN implementation

\- \[ ] Alarm threshold calibration

\- \[ ] Model evaluation

\- \[ ] Results comparison

\- \[ ] Final conclusions



\## Limitations



This project is currently under development and is intended for educational and research purposes.



Model performance has not yet been evaluated. Additional validation, temporal leakage analysis and testing under real-world conditions are required.



This project is not intended to replace official flood monitoring or emergency warning systems.



\## Author



\*\*Isabel Paredes\*\*



Artificial Intelligence \& Big Data — IES Abastos



Valencia, Spain

