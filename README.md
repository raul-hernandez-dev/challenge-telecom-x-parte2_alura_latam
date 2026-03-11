# 🤖 TelecomX LATAM — Modelado Predictivo de Churn

Pipeline de machine learning para predecir la cancelación de clientes de TelecomX LATAM, permitiendo anticiparse al problema y aplicar estrategias de retención basadas en datos.

> 📎 Este proyecto es la continuación del análisis exploratorio realizado en [`TelecomX_LATAM.ipynb`](../TelecomX_LATAM.ipynb).

---

## 📁 Estructura del repositorio

```
├── TelecomX_LATAM_ML.ipynb    # Modelado predictivo de churn (este archivo)
└── README.md                  # Este archivo
```

---

## 🗂️ Fuente de datos

```
https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/main/TelecomX_Data.json
```

Los datos se cargan directamente desde la API pública en cada ejecución. No se requiere descarga manual.

---

## 🔄 Pipeline del proyecto

| Paso | Descripción |
|------|-------------|
| 📌 Carga de datos | Extracción y transformación heredada del EDA |
| 🔧 Preparación | Codificación, balanceo con SMOTE y normalización |
| 🔍 Correlación | Matriz de correlación, boxplots y scatter plots |
| 🤖 Modelado | Entrenamiento y evaluación de 4 modelos |
| 📄 Informe | Interpretación de variables y estrategias de retención |

---

## 🧠 Modelos entrenados

| Modelo | Normalización | Justificación |
|--------|:---:|---------------|
| Regresión Logística | ✅ Sí | Sensible a la escala; los coeficientes requieren datos normalizados |
| KNN (k=7) | ✅ Sí | Basado en distancias; la escala afecta directamente la clasificación |
| Árbol de Decisión | ❌ No | Basado en umbrales; invariante a la escala de los datos |
| Random Forest | ❌ No | Ensemble de árboles; no requiere normalización |

---

## 📊 Métricas de evaluación

Se utilizaron las siguientes métricas para evaluar y comparar los modelos:

- **Exactitud (Accuracy)**
- **Precisión (Precision)**
- **Recall**
- **F1-Score**
- **AUC-ROC**
- **Matriz de confusión**
- **Curvas ROC comparativas**
- **Cross-validation 5-fold** para diagnóstico de overfitting

---

## ⚖️ Manejo del desbalance de clases

El dataset presenta un desbalance de aproximadamente **74% / 26%** entre clientes que permanecen y los que cancelan. Para corregirlo se aplicó **SMOTE** (*Synthetic Minority Over-sampling Technique*) exclusivamente sobre el conjunto de entrenamiento, preservando la distribución real en el conjunto de prueba.

---

## 🛠️ Tecnologías utilizadas

- **Python 3**
- `pandas` / `numpy` — manipulación de datos
- `matplotlib` / `seaborn` — visualizaciones
- `scikit-learn` — modelos, métricas y preprocesamiento
- `imbalanced-learn` — SMOTE para balanceo de clases
- `requests` — consumo de API

---

## 🚀 Cómo ejecutar

1. Abre `TelecomX_LATAM_ML.ipynb` en [Google Colab](https://colab.research.google.com/)
2. Ejecuta todas las celdas en orden (`Runtime > Run all`)
3. La primera celda instala automáticamente `imbalanced-learn`; las demás dependencias ya están disponibles en Colab

---

## 📈 Resultados principales

- El modelo con **mejor desempeño fue Random Forest**, con el F1-Score y AUC-ROC más altos
- Los **3 factores más influyentes** en la cancelación son:
  1. Tipo de contrato mensual (sin compromiso a largo plazo)
  2. Baja antigüedad del cliente (primeros 12 meses)
  3. Cargo mensual elevado sin servicios adicionales contratados

---

## 💡 Estrategias de retención recomendadas

- **Intervención temprana** en los primeros 6 meses de vida del cliente
- **Incentivos para migrar** de contratos mensuales a anuales o bianuales
- **Bundling de servicios** de soporte técnico y seguridad online en planes básicos
- **Sistema de alertas predictivas** usando el score del modelo en producción
- **Revisión de precios** para clientes de alto cargo con baja antigüedad

