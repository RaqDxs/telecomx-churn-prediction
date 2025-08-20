Telecom X - Predicción de Evasión de Clientes (Churn Prediction)

Este proyecto corresponde a la segunda parte del Challenge Telecom X, donde ahora el rol es de Científico/a de Datos.
La misión principal es construir modelos predictivos que permitan anticipar qué clientes tienen mayor riesgo de evasión y qué variables influyen en ese comportamiento.

De esta manera, la empresa Telecom X podrá implementar estrategias personalizadas de retención.

🎯 Objetivos del proyecto

✔️ Preparar y transformar los datos tratados en la Parte 1.
✔️ Identificar las variables más influyentes en la evasión de clientes.
✔️ Construir y entrenar modelos de Machine Learning.
✔️ Evaluar los modelos mediante métricas de desempeño.
✔️ Generar un informe con conclusiones estratégicas para la empresa.

🛠️ Tecnologías utilizadas

Python 3

Pandas & NumPy → manipulación y preparación de datos

Matplotlib & Seaborn → visualización de datos

Scikit-learn → construcción y evaluación de modelos de Machine Learning

Google Colab / Jupyter Notebook → desarrollo interactivo

📂 Estructura del repositorio
telecomx-churn-prediction/
│── data/
│   └── churn_clean.csv         # dataset tratado de la Parte 1
│
│── notebooks/
│   └── 01_preparacion_datos.ipynb   # limpieza adicional, normalización y EDA
│   └── 02_modelado.ipynb            # entrenamiento y evaluación de modelos
│
│── src/
│   └── preprocess.py    # funciones de preprocesamiento
│   └── models.py        # funciones de modelado y evaluación
│
│── reports/
│   └── informe_modelos.md   # resultados, métricas y conclusiones estratégicas
│
│── requirements.txt   # librerías necesarias
│── README.md          # documentación principal

📊 Flujo de trabajo

Preparación de datos

Eliminar columnas irrelevantes.

Evaluar balance de clases (churn vs no churn).

Normalizar / estandarizar variables numéricas.

Codificar variables categóricas.

Análisis de correlación y selección de variables

Identificar qué variables explican mejor la evasión.

Reducir dimensionalidad si es necesario.

Modelado

Entrenar modelos supervisados como:

Regresión Logística

Árboles de Decisión / Random Forest

Gradient Boosting

Comparar métricas de desempeño: Accuracy, Precision, Recall, F1-score, AUC-ROC.

Evaluación y Conclusiones

Determinar qué modelo predice mejor la evasión.

Identificar los clientes con mayor riesgo.

Generar recomendaciones estratégicas para la empresa.

🚀 Ejecución del proyecto

Clonar el repositorio:

git clone https://github.com/RaqDxs/telecomx-churn-prediction.git
cd telecomx-churn-prediction


Crear un entorno virtual (opcional):

python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows


Instalar dependencias:

pip install -r requirements.txt


Abrir los notebooks y ejecutar los análisis paso a paso.

📈 Resultados esperados

Identificación de perfiles de clientes en riesgo de evasión.

Modelos predictivos entrenados y evaluados.

Insights sobre las variables más influyentes en la cancelación.

Conclusiones estratégicas para mejorar la retención de clientes.

👩‍💻 Autor

Repositorio desarrollado por RaqDxs
 ✨
Parte del programa One | Alura + Oracle.
