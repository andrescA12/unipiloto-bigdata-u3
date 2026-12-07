# Guía Técnica de KPIs, Modelo Estrella y DAX — Dashboard Unidad 3 (DataCo Supply Chain)

## 1. Arquitectura del Modelo Semántico (`dashboard_supplychain_u3`)
El modelo en **Power BI Desktop** consume las 6 tablas exportadas desde **Databricks Serverless** (`workspace.supplychain_u3`) en `E:\unipiloto-bigdata-u3\data\exports\`:
- **Tabla de hechos:** `gold_fact_operaciones` (`172.765` envíos despachados, excluyendo `7.754` órdenes `CANCELED` y `SUSPECTED_FRAUD` para evitar sesgar el cumplimiento logístico).
- **Dimensiones:** `gold_dim_productos` (`118` SKUs), `gold_dim_clientes_clusters` (`20.261` clientes activos segmentados con *K-Means* $k=4$), `dim_calendario` (DAX).
- **Tablas analíticas y de gobierno:** `gold_pronostico_mensual` (serie histórica + corte ERP + proyección estacional H1-2018 con `MAPE = 4,48 %`), `auditoria_sesgos_ova` y `auditoria_metricas_ml`.

---

## 2. Diccionario Estratégico de KPIs (Criterio 15 % Rúbrica Unidad 3)

| KPI | Fórmula DAX / Definición | Valor Real | Meta / Umbral | Propósito Estratégico |
| :--- | :--- | :---: | :---: | :--- |
| **Cumplimiento OTIF real (%)** | `AVERAGE(gold_fact_operaciones[Cumple_OTIF])` | **42,71 %** | $\ge 85,0 \%$ | Medir fiabilidad real de entregas a tiempo sobre órdenes efectivamente despachadas. |
| **Facturación neta (USD)** | `SUM(gold_fact_operaciones[Order_Item_Total])` | **USD 31,64 M** | Crecimiento $+5 \%$ | Monitorear ingresos netos descontando promociones comerciales. |
| **Utilidad operativa neta** | `SUM(gold_fact_operaciones[Benefit_Per_Order])` | **USD 3,81 M** | Margen $\ge 15 \%$ | Evaluar rentabilidad real descontando costos operativos y descuentos (`12,03 %` actual). |
| **Erosión por pérdidas** | `CALCULATE(SUM(Benefit_Per_Order), Es_Orden_Deficitaria=1)` | **-USD 3,71 M** | $> -\text{USD } 0,5\text{ M}$ | Cuantificar destrucción de valor en las `32.295` líneas con margen negativo (`18,69 %`). |
| **Error pronóstico (MAPE)** | Backtesting 6 meses (Holt-Winters estacional) | **4,48 %** | $< 10,0 \%$ | Certificar precisión estadística del plan de demanda e inventarios H1-2018. |
| **ROC-AUC Random Forest** | Validación estratificada 80/20 previa al despacho | **79,90 %** | $\ge 75,0 \%$ | Anticipar envíos con riesgo de retraso antes de que salgan de bodega. |
| **Ingresos clúster en fuga (`C4`)** | `CALCULATE(SUM(Ventas_Netas_USD), Segmento="C4...")` | **USD 7,38 M** | Retención $\ge 80 \%$ | Dimensionar el capital comercial expuesto en `3.837` clientes inactivos que sufrieron `83,16 %` de retrasos. |

---

## 3. Estructura de las 2 Vistas Ejecutivas (Criterio 30 % Rúbrica — Máximo 2 Páginas)
1. **Página 1 (`01 · Operación y Pronóstico`):** Slicers globales, 5 KPIs operativos/financieros, **línea de tendencia histórica + pronóstico H1-2018**, **barras de incumplimiento por modo de envío** (*First Class* `100 %` tardío, *Second Class* `79,83 %`), **barras por mercado global** y **Top 7 categorías por utilidad**.
2. **Página 2 (`02 · Riesgo ML y Clústeres`):** Slicers analíticos, 5 KPIs predictivos, **diagrama de dispersión multidimensional K-Means** (*% retraso sufrido* vs. *score de riesgo de fuga*, tamaño por ventas), **columnas agrupadas de riesgo ML por modo de envío**, **barras de facturación por clúster** y **matriz ejecutiva de los 4 clústeres**.
