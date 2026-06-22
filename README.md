# 📊 Proyecto End-to-End: Analítica de Pedidos

**Simulación completa de un proyecto de datos con limpieza ETL y dashboard en Power BI**

> Proyecto educativo que demuestra: análisis exploratorio → limpieza de datos → modelado → visualización interactiva

---

## 🎯 ¿Qué encontrarás aquí?

| Documento | Contenido |
|-----------|----------|
| **[📌 INICIO.md](INICIO.md)** | **👈 Comienza aquí** - Guía rápida, cómo ejecutar, requisitos |
| **[🔧 DOCUMENTACION_ETL.md](DOCUMENTACION_ETL.md)** | Detalles técnicos del proceso de limpieza y transformación |
| **[📈 Dashboard](pbix/dashboard_v1.pbix)** | Archivo interactivo en Power BI (requiere Power BI Desktop) |

---

## ⚡ Inicio Rápido

```bash
# 1. Clonar
git clone <tu-repositorio>
cd proyecto_datos_v1

# 2. Ejecutar notebooks en orden
# - 1_analisis_exploratorio.ipynb
# - 2_pipeline_limpieza.ipynb

# 3. Ver resultados en data/processed/
```

---

## 📁 Contenido del Proyecto

```
├── notebooks/               # Análisis y pipeline de limpieza
│   ├── 1_analisis_exploratorio.ipynb
│   └── 2_pipeline_limpieza.ipynb
├── data/
│   ├── raw/                 # Datos originales (sucios)
│   └── processed/           # Datos limpios (ETL)
├── pbix/
│   └── dashboard_v1.pbix    # Dashboard interactivo
├── INICIO.md                # Documentación completa
└── DOCUMENTACION_ETL.md     # Detalles técnicos
```

---

## 🔍 Resumen del Proyecto

**Objetivo:** Limpiar datos sucios y crear un dashboard de monitoreo de ventas

**Stack Tecnológico:**
- Python (Pandas, NumPy)
- Jupyter Notebooks
- Power BI Desktop

**KPIs Principales:**
- Ingresos Totales: $725K USD
- Pedidos Entregados: 507K órdenes
- Efectividad: 69.94%

---

## 📖 Documentación Completa

👉 **Para la guía paso a paso, requisitos e instrucciones, ve a [INICIO.md](INICIO.md)**

👉 **Para detalles técnicos del ETL, ve a [DOCUMENTACION_ETL.md](DOCUMENTACION_ETL.md)**

---

## 📝 Licencia

MIT License - Ver [LICENSE](LICENSE) para detalles

---

**Autor:** Juaquin Carrillo  
**Última actualización:** Junio 2026
