# 📈 Proyecto de Análisis Exploratorio de Datos (EDA) de Ventas

Este proyecto realiza un análisis exploratorio integral de un conjunto de datos transaccionales para identificar patrones de rendimiento, distribución de ingresos y el impacto de variables clave (precio, cantidad, tiempo y canal de marketing) en las ventas totales.

El objetivo principal es traducir los hallazgos estadísticos y visuales en **conclusiones de negocio accionables** para optimizar la estrategia de precios y el rendimiento por canal.

---

## 🛠️ Tecnologías y Librerías Utilizadas

* **Python:** Lenguaje principal de análisis.
* **`pandas`:** Manipulación, limpieza y agregación de datos (Data Wrangling).
* **`numpy`:** Soporte para operaciones numéricas.
* **`matplotlib.pyplot` y `seaborn`:** Generación de gráficos estáticos de alta calidad (Boxplots, Heatmaps, Violin Plots).
* **`plotly.express`:** Creación de visualizaciones interactivas (Scatter Plots y Gráficos de Líneas) para explorar la evolución temporal y segmentación por canal.

---

## 🔑 Hallazgos y Conclusiones Clave

### 1. Dinámica de Rentabilidad

* **Factor Clave de Ingresos:** Se determinó que la **Cantidad Vendida** es el principal impulsor de los ingresos totales ($\rho = 0.77$). Aumentar el volumen de unidades por transacción es la estrategia más efectiva para escalar las ventas.
* **Correlación Precio-Ventas:** Existe una correlación moderada entre `precio` y `ventas_totales` ($\rho = 0.56$), lo que valida la importancia de la estrategia de precios, aunque el volumen sea más influyente.

### 2. Rendimiento Temporal y Riesgo

* **Pico Anual:** El análisis de la serie de tiempo mostró que el pico de ingresos se alcanzó en **Abril/Mayo**.
* **Vulnerabilidad Crítica:** Se identificó una **caída drástica y anómala en Junio**, señalando una dependencia significativa de factores estacionales o promocionales no sostenibles que requiere una investigación de causa raíz (Próximo paso del análisis).

### 3. Distribución de Ingresos

* **Equidad de Categorías:** Las tres categorías principales (**Decoración, Electrodomésticos, Electrónica**) contribuyen de manera casi idéntica a los ingresos totales y presentan distribuciones de valor de venta muy similares (ver Boxplots).
* **Uniformidad de Canales:** Los gráficos de violín confirmaron que la **distribución del valor de las transacciones es idéntica** en todos los canales de marketing (RMSS, Email, TV). La inversión en marketing debe basarse en el **Costo de Adquisición por Canal (CAC)**, no en la expectativa de un ticket de compra promedio más alto.

---

## 🖼️ Visualizaciones Destacadas

* **Matriz de Correlación:** Muestra la fuerza de las relaciones entre las variables clave.
* **Evolución de Ventas Mensuales:** Resalta el patrón irregular y la caída crítica de Junio.
* **Distribución de Ventas por Canal (Violin Plot):** Confirma la uniformidad del valor de las transacciones en todos los canales.

---

## 🚀 Próximos Pasos (Oportunidades de Mejora)

1.  **Análisis de Causa Raíz de Junio:** Filtrar las transacciones de Junio para identificar los productos y/o canales que contribuyeron más a la caída.
2.  **Segmentación de Clientes:** Realizar un análisis RFM para segmentar la base de clientes y enfocar las estrategias de volumen en los segmentos de mayor valor.
