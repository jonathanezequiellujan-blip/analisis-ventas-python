# 📊 Análisis exploratorio de ventas con Python

Análisis de más de 96.000 pedidos de **Olist**, el mayor marketplace de Brasil, para identificar patrones de ventas, concentración del negocio y el impacto de la logística en la satisfacción del cliente.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jonathanezequiellujan-blip/analisis-ventas-python/blob/main/analisis_ventas_python.ipynb)

## 🛠️ Herramientas
- **Python** (pandas, matplotlib)
- **Google Colab**
- **Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (2016-2018)

## ❓ Preguntas de negocio
1. ¿Las demoras en la entrega afectan la calificación de los clientes?
2. ¿Cómo evolucionó la facturación en el tiempo?
3. ¿Qué categorías generan más ingresos?
4. ¿Dónde están los clientes y qué regiones sufren más demoras?

## 🔍 Proceso
- Carga y unión de 6 tablas relacionales (pedidos, productos, clientes, reseñas, categorías)
- Limpieza: conversión de fechas, análisis de nulos y detección de inconsistencias (8 pedidos "entregados" sin fecha de entrega)
- Creación de métricas: días de entrega, pedidos con demora, facturación mensual
- Agrupaciones, rankings y visualizaciones

## 💡 Hallazgos principales

### 1. Las demoras destruyen la satisfacción
Los pedidos que llegan tarde reciben **2,57 estrellas** contra **4,29** de los que llegan a tiempo: **40% menos**. Solo el 8,1% de los pedidos se demora, pero el impacto es muy alto.

![Calificación según puntualidad](grafico_reviews.png)

### 2. Crecimiento en 2017 y estancamiento en 2018
La facturación creció fuerte durante 2017, con su pico en el **Black Friday** (noviembre), y se estabilizó en 2018 entre R\$ 0,8 y 1 millón mensual.

![Facturación mensual](grafico_facturacion.png)

### 3. Pocas categorías concentran el negocio
**10 de 71 categorías (14%) generan el 62,4% de la facturación** total de R\$ 13,2 millones.

![Top 10 categorías](grafico_categorias.png)

### 4. Brecha logística regional
SP, RJ y MG concentran el **63,3% de la facturación**. Los estados del norte y nordeste tienen las peores tasas de demora: Alagoas llega al **23,9%**, casi 3 veces el promedio. **Río de Janeiro** es el segundo mercado y tiene 13,5% de demoras, lo que lo convierte en la prioridad logística por volumen.

![Demoras por estado](grafico_demoras_estado.png)

## ✅ Recomendaciones
- Priorizar la mejora logística en Río de Janeiro por su volumen de pedidos.
- Revisar los plazos estimados de entrega en el norte y nordeste, o evaluar centros de distribución regionales.
- Concentrar stock y campañas en las categorías del top 10, especialmente para el Black Friday.

## 🔗 Otros proyectos
- [Análisis de ventas con SQL](https://github.com/jonathanezequiellujan-blip/analisis-ventas-sql): el mismo dataset analizado con PostgreSQL.

---
**Jonathan Luján** · [LinkedIn](https://linkedin.com/in/jonathan-lujan)
