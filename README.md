# ☕ Dashboard de Ventas y Rentabilidad — Coffee Sales 2019-2022

![Excel](https://img.shields.io/badge/Herramienta-Microsoft%20Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Completado-success)
![Metodología](https://img.shields.io/badge/Metodología-CRISP--DM-blue)

Dashboard interactivo desarrollado en Microsoft Excel para analizar el volumen de ventas y la rentabilidad de una empresa de café, apoyando la toma de decisiones estratégicas del equipo de ventas.

---

## 📊 Vista previa del dashboard

![Dashboard Preview](assets/dashboard_preview.png)

---

## 🎯 Objetivo de negocio

> *"Ayudar al equipo de ventas a determinar qué productos tienen mayor volumen de ventas y su rentabilidad, entendiendo el revenue y las ganancias generadas por cada segmento en función de características como variedad de café, nivel de tostión, presentación y precio de venta, y su comportamiento a lo largo del tiempo."*

---

## 📁 Dataset

| Característica | Detalle |
|---|---|
| **Registros** | 1,000 órdenes |
| **Período** | Enero 2019 — Agosto 2022 |
| **Tablas origen** | `orders`, `customers`, `products` |
| **Variable objetivo** | `Sales` (revenue por orden) |
| **Métrica secundaria** | `Total Profit` (ganancia por orden) |
| **Fuente** | Coffee Sales Dataset — Mo Chen |

**Variables incluidas:** Order ID, Order Date, Customer ID, Product ID, Quantity, Customer Name, Country, Coffee Type, Roast Type, Size, Unit Price, Sales, Total Profit.

---

## 🔬 Metodología

El proyecto sigue la metodología **CRISP-DM** adaptada a Excel:

### 1. 📋 Definición del objetivo de negocio
Identificación del stakeholder (equipo de ventas), las métricas objetivo (Revenue y Profit) y las variables de producto y temporales.

### 2. ✅ Validación del dataset
- Verificación de tipo de dato en `Order Date` mediante `MONTH()` — confirmado como fecha real
- Validación de rangos numéricos en `Sales`, `Unit Price` y `Quantity`
- Identificación de nulos en `Email` — irrelevante para el análisis de ventas
- Verificación de 3 países únicos: United States, Ireland, United Kingdom

### 3. 🧹 Limpieza y consolidación de datos
- Consolidación de 3 tablas (`orders`, `customers`, `products`) en `Clean_Data`
- Uso de `XLOOKUP` e `INDEX(MATCH, MATCH)` para traer campos de clientes y productos
- Creación de `Coffee Type Name` y `Roast Type Name` con `IFS()` para nombres completos

### 4. 🔄 Transformación de datos

| Columna nueva | Función | Propósito |
|---|---|---|
| `Sales` | `Unit Price × Quantity` | Revenue por orden |
| `Profit per Unit` | `XLOOKUP` desde `products` | Margen unitario por producto |
| `Total Profit` | `Profit per Unit × Quantity` | Ganancia real por orden |
| `Year` | `YEAR()` | Comparación anual |
| `Month Order` | `MONTH()` | Ordenamiento temporal correcto |

**Hallazgo en transformación:** el margen de ganancia está determinado exclusivamente por el tipo de café, con un ratio constante por variedad:

| Variedad | Margen |
|---|---|
| Liberica | 13% |
| Excelsa | 11% |
| Arabica | 9% |
| Robusta | 6% |

### 5. 🔍 Análisis Exploratorio (EDA)
Cálculo de Revenue y Profit por segmento usando `SUMIFS()`, con margen global del **10%** como baseline de referencia.

| Variable | Líder Revenue | Líder Profit | ¿Hay tensión? |
|---|---|---|---|
| Coffee Type | Excelsa ($12,306) | Liberica ($1,568) | ✅ Sí |
| Roast Type | Light (38.45%) | Dark (10.17%) | ⚠️ Marginal |
| Size | 2.5 Kg (52.70%) | 0.5 Kg (10.13%) | ⚠️ Marginal |
| Country | US (78.96%) | UK (10.18%) | ⚠️ Marginal |

### 6. 📐 Tablas dinámicas
4 tablas dinámicas conectadas a la tabla `Coffee_Data`:
- `PT_CoffeeType`: Revenue + Profit por variedad
- `PT_Size`: Revenue por tamaño de presentación
- `PT_Timeline`: Revenue agrupado por año y mes
- `PT_KPIs`: Totales globales para tarjetas KPI

### 7. 📈 Gráficos
- **Combo chart** (barras + línea con eje secundario): Revenue y Profit por Coffee Type
- **Barras progresivas**: Revenue por tamaño de presentación
- **Gráfico de línea doble**: Tendencia real vs. proyección anualizada 2019-2022

### 8. 🎨 Dashboard interactivo
- Paleta temática: crema `#F5F1EA`, marrón oscuro `#4E342E`, caramelo `#C68B59`, verde musgo `#6B8E5A`
- 4 tarjetas KPI: Ingresos Totales, Ganancia Total, Total Órdenes, Margen Global
- Timeline slicer para filtrado por período
- 2 segmentadores: Roast Type Name, Country

---

## 📌 Hallazgos principales

### 1. ⏱️ Tendencia de ventas 2019-2022
El negocio creció entre 2019 y 2021, alcanzando su pico en 2021 con $13,766. En 2022 muestra una desaceleración hacia niveles de 2019-2020, aunque los datos cubren solo 8 meses — el año anualizado proyecta $10,643, comparable a períodos anteriores.

![Gráfico Tendencia](assets/grafico_tendencia.png)

### 2. ⚖️ Tensión estratégica: Revenue vs. Profit
Excelsa lidera en Revenue ($12,306) pero Liberica lidera en margen de ganancia (13% vs. 11%). El equipo de ventas enfrenta una decisión de portafolio: priorizar volumen (Excelsa) o rentabilidad (Liberica).

![Gráfico Coffee Type](assets/grafico_coffee_type.png)

### 3. 🌿 Tostión Light como líder de ventas
La tostión Light genera el mayor revenue con una participación del 38%, probablemente por preferencia del consumidor. Los márgenes son prácticamente idénticos entre los tres niveles de tostión, lo que hace de Light la opción natural para impulsar comercialmente.

---

## 💡 Producto de mayor potencial

> *"El café Liberica de tostión Light en presentación de 2.5 Kg maximiza simultáneamente revenue y rentabilidad: Liberica supera a los demás tipos por 2 puntos porcentuales en margen; la presentación de 2.5 Kg lidera ingresos con 52% de participación; y Light registra el mayor revenue con 38% de participación."*

---

## 💼 Recomendaciones de negocio

1. **Priorizar el café Liberica de tostión Light en presentación de 2.5 Kg**, ya que es el producto con mayores ganancias dentro de la oferta, lo que podría aumentar las ventas y ganancias totales en próximos períodos.

2. **Aumentar la inversión en los mercados de Irlanda y Reino Unido**, que registran los porcentajes de ingreso más bajos (15% y 6% respectivamente), lo que podría diversificar la base de ingresos actualmente concentrada en un 79% en Estados Unidos.

3. **Recopilar datos de estructura de costos** (producción, logística) para identificar las causas reales de la tensión entre Revenue y Profit por variedad, y tomar decisiones de portafolio con mayor precisión.

---

## ⚠️ Limitaciones del análisis

- No existen datos de estructura de costos que expliquen por qué el margen varía entre variedades — la tensión Revenue vs. Profit es observable pero no explicable con los datos disponibles.
- Con 1,000 registros la muestra es limitada para generalizaciones. Los valores nulos en `Email` impedirían además desarrollar un proyecto CRM completo para análisis de comportamiento de clientes.
- Los datos de 2022 cubren únicamente enero-agosto, por lo que las comparaciones anuales directas subestiman el rendimiento real de ese año.

---

## 🛠️ Herramientas utilizadas

- **Microsoft Excel** — Tablas dinámicas, combo charts, Timeline slicer, `XLOOKUP`, `INDEX(MATCH,MATCH)`, `SUMIFS()`, `IFS()`, `YEAR()`, `MONTH()`
- **Metodología CRISP-DM** — Estructura del proceso de análisis

---

## 📂 Estructura del repositorio

```
coffee-sales-dashboard/
│
├── README.md
├── coffee_sales_dashboard.xlsx
│
└── assets/
    ├── dashboard_preview.png
    ├── grafico_coffee_type.png
    └── grafico_tendencia.png
```

---

## 👤 Autor

**Santiago**
Estudiante de Ingeniería de Sistemas — Colombia
[LinkedIn](#https://www.linkedin.com/in/santiagooc) · [GitHub](https://github.com/santiagoortizc)

---

*Proyecto desarrollado como parte de un portafolio de análisis de datos con metodología profesional.*
