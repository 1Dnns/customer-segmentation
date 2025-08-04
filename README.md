# Segmentación de Clientes con RFM y Clustering

Este proyecto aplica técnicas de aprendizaje no supervisado para segmentar clientes en base a sus patrones de compra, utilizando la metodología **RFM (Recency, Frequency, Monetary)** y el algoritmo de clustering **K-Means**.

La segmentación se basa en datos reales de transacciones de una tienda online, y tiene como objetivo identificar distintos tipos de clientes para diseñar estrategias de marketing más efectivas.

---

## 📌 Objetivos del proyecto

- Procesar y limpiar un conjunto de datos reales de transacciones.
- Calcular métricas RFM por cliente.
- Aplicar escalado de variables y análisis exploratorio.
- Seleccionar el número óptimo de clusters.
- Aplicar el algoritmo de K-Means para segmentación.
- Analizar e interpretar los resultados de cada segmento.
- Visualizar los clusters en espacios 2D y 3D.

---

## 🛠️ Tecnologías y herramientas

- Python (pandas, numpy, matplotlib, seaborn)
- scikit-learn (StandardScaler, KMeans, silhouette_score, PCA)
- Jupyter Notebook

---

## 📁 Estructura del proyecto

clustering-clientes-rfm/
├── data/ # Dataset procesado
├── notebooks/
│ ├── 01_preparacion_datos_rfm.ipynb
│ └── 02_modelado_clustering_clientes.ipynb
├── README.md

---

## 📊 Dataset

- **Fuente:** [Online Retail Dataset - UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/online+retail)
- **Descripción:** Transacciones de una tienda online del Reino Unido entre 2010 y 2011.

---

## 📈 Resultados

Se identificaron 4 segmentos de clientes con comportamientos claramente diferenciados:

- **Clientes VIP:** alta frecuencia, gasto elevado, compras recientes.
- **Clientes leales:** buena frecuencia y gasto.
- **Clientes promedio:** comportamiento intermedio.
- **Clientes inactivos:** baja frecuencia y gasto, compras antiguas.

Cada grupo puede ser utilizado para acciones personalizadas como retención, promociones o reactivación.

---

## 👤 Autor

**Denis Bravo**  
