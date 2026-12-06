# Unidad 3: Creación de un Dashboard para la Toma de Decisiones Estratégicas en Supply Chain (Big Data — UniPiloto)

Proyecto práctico del módulo **Big Data (CSE10C2)** de la **Especialización en Inteligencia Artificial (Universidad Piloto de Colombia)** orientado al análisis descriptivo, auditoría de sesgos, modelado predictivo (*Machine Learning*) y diseño de un **dashboard ejecutivo de 2 páginas en Power BI** para optimizar entregas a tiempo (OTIF), rentabilidad logística y planificación de demanda global sobre el conjunto de datos real **DataCo Smart Supply Chain** (180.519 órdenes, 5 mercados globales).

- **Equipo:** Equipo de trabajo Big Data 14
  - Daniel Felipe Rodríguez
  - Juan Camilo Vega
  - Andrés Camilo Rojas Pinto
  - Karen Linares
- **Módulo:** Big Data (CSE10C2) — **Docente:** Sergio David Diaz Veru
- **Arquitectura:** GitHub → Databricks Free Edition (Serverless + Unity Catalog `workspace.supplychain_u3`) → Power BI Desktop (`.pbix`, máx. 2 páginas)
- **Fuente del dataset (APA 7.ª ed.):** Constante, F., Silva, F., & Pereira, A. (2019). *DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS* (Versión 5) [Conjunto de datos]. Mendeley Data. https://doi.org/10.17632/8gx2fvg2k6.5

---

## 1. Arquitectura Funcional Big Data y Modelo DIKW (Marco OVA Unidad 3)

```text
DataCoSupplyChainDataset.csv (180.519 órdenes, Volumen UC)
        │
        ▼
┌────────────────────────────────────────┐
│ 1. INGESTA Y GOBERNANZA (Data)         │  bronze_dataco_supplychain
│    Anonimización RGPD / Ley 1581       │  Supresión de PII (Email, Password, Street)
└──────────────────┬─────────────────────┘
                   │ Limpieza, tipado, control de cancelaciones/fraudes y sesgos
                   ▼
┌────────────────────────────────────────┐
│ 2. PROCESAMIENTO Y SESGOS (Information)│  silver_operaciones_logisticas
│    Auditoría 4 sesgos (OVA Cap. 3.3)   │  Selección, Representación, Confirmación, Medición
└──────────────────┬─────────────────────┘
                   │ Machine Learning en PySpark / Scikit-Learn
                   ▼
┌────────────────────────────────────────┐
│ 3. ANALÍTICA PREDICTIVA (Knowledge)    │  • Clasificación Riesgo de Retraso / Fuga
│    Esquema Estrella en Capa Oro        │  • Clustering K-Means (Clientes y Rutas)
│                                        │  • Pronóstico Mensual de Demanda e Ingresos
└──────────────────┬─────────────────────┘
                   │ Exportación CSV → Power BI Desktop (Máximo 2 páginas)
                   ▼
┌────────────────────────────────────────┐
│ 4. DECISIÓN ESTRATÉGICA (Wisdom)       │  • Página 1: Desempeño Logístico, OTIF y Pronóstico
│    Dashboard Ejecutivo (DDDM)          │  • Página 2: Riesgo ML, K-Means y Rentabilidad
└────────────────────────────────────────┘
```

---

## 2. Estructura del Repositorio

```text
unipiloto-bigdata-u3/
├── README.md                                   # Guía operativa y arquitectura del proyecto
├── .gitignore                                  # Excluye datasets pesados (~91 MB), CSV y ZIP
├── notebooks/
│   └── 01_supplychain_ml_sesgos_u3.ipynb       # Pipeline PySpark: Limpieza, 4 Sesgos OVA y 3 Modelos ML
├── powerbi/
│   ├── dashboard_supplychain_u3.pbix           # Dashboard ejecutivo interactivo (estrictamente 2 páginas)
│   └── dashboard_supplychain_u3.pbip           # Proyecto PBIR v4.0 + modelo estrella DAX
├── docs/
│   ├── Informe_Tecnico_U3_Equipo_BigData_14.pdf  # Reporte final APA 7.ª ed. (≤ 5 págs. cuerpo / ≤ 8 total)
│   ├── Informe_Tecnico_U3_Equipo_BigData_14.docx # Versión editable en Microsoft Word
│   ├── capturas/                               # Evidencias del dashboard y modelos predictivos
│   └── referencias/                            # Guía y rúbrica oficial de la Unidad 3
└── data/                                       # Ignorado por Git (solo .gitkeep versionados)
    ├── raw/                                    # DataCoSupplyChainDataset.csv (local)
    └── exports/                                # Tablas limpias y predicciones ML para Power BI
```
