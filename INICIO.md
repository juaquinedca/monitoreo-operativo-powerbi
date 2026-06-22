# Informe Ejecutivo: Monitoreo Operativo y Analítica de Pedidos

**Área:** Operaciones y Business Intelligence  
**Fecha de Reporte:** Junio 2026  
**Autor:** Juaquin Carrillo (Ingeniero en Informática)

> **Nota de Arquitectura del Proyecto:** Este es un proyecto de simulación de extremo a extremo (End-to-End). Los datos utilizados son completamente ficticios para recrear un entorno operativo real, incluyendo errores comunes de bases de datos para poner a prueba la etapa de limpieza (ETL).
>
> **Dashboard Interactivo:** El archivo fuente con el modelo de datos y las medidas interactivas se encuentra en este repositorio: [Dashboard.pbix](pbix/dashboard_v1.pbix) (requiere Power BI Desktop).

---

## 🚀 Cómo Usar Este Proyecto

### Requisitos
- Python 3.8+ con pandas, numpy, jupyter
- Power BI Desktop (para visualizar el archivo .pbix)
- Jupyter Notebook

### Instrucciones Rápidas
1. **Clonar el repositorio:**
   ```bash
   git clone <tu-repositorio>
   cd proyecto_datos_v1
   ```

2. **Ejecutar los notebooks en orden:**
   - `1_analisis_exploratorio.ipynb` → Exploración de datos raw
   - `2_pipeline_limpieza.ipynb` → Limpieza y transformación ETL

3. **Ver los resultados:**
   - Datos procesados: `data/processed/`
   - Visualizaciones: `pbix/dashboard_v1.pbix` (requiere Power BI)

---

## 1. Resumen Ejecutivo

Este informe analiza las ventas y el estado de los pedidos durante 2026. Usando los datos históricos, creamos un panel interactivo para entender cuánto estamos vendiendo, en qué regiones y cuántos pedidos se completan con éxito.

### KPIs Principales:
*   **Ingresos Totales:** $725 mil USD totales en el año.
*   **Pedidos Entregados:** 507 mil órdenes completadas con éxito.
*   **Efectividad de Ventas:** 69,94%. Esto significa que casi el 30% de los pedidos se cancelan o quedan pendientes, lo que representa un problema que el equipo de logística debe revisar.

![KPIs Principales](img/kpis_principales.png)


## 2. Análisis por Región

Las ventas se concentran fuertemente en el centro del país. Tenemos regiones con excelente rendimiento y otras que están quedando atrás.

### Puntos Clave:
*   **La región líder:** **Valparaíso** es la que más vende, aportando **$203.987 USD**. Está muy por encima de las demás.
*   **Rendimiento Medio:** **Biobío** y la **Región Metropolitana** tienen un comportamiento muy similar y estable, ocupando el segundo y tercer lugar en ventas.
*   **Zonas Bajas (Críticas):** **Antofagasta** vende menos ($110.203 USD) y **Maule** es la más baja de todas, cerrando con **$98.451 USD**.

![región líder](img/región_lider.png)

### Plan de Acción:
1.  **Copiar lo bueno:** Revisar qué se está haciendo bien en Valparaíso (en logística y distribución) para aplicarlo en Antofagasta.
2.  **Plan para Maule:** Crear una estrategia o revisar los transportes en el Maule, ya que vende menos de la mitad que Valparaíso.

## 3. Análisis de Ventas en el Tiempo (Alerta de Datos)

El gráfico de "Ingresos Totales en el Tiempo" muestra un cambio muy raro y preocupante a partir de mayo de 2026. El año se divide en dos partes:

### Lo que vemos en el gráfico:
*   **Enero a Abril 2026:** El gráfico se mueve normalmente día a día, con picos altos de hasta $35.000 USD y bajadas normales.
*   **Mayo a Octubre 2026:** El gráfico se rompe. Deja de mostrar el movimiento diario y se convierte en líneas rectas largas con casi ningún punto de información.

![Ventas en el Tiempo](img/ventas_tiempo.png)

### ¿Qué puede estar pasando? (Hipótesis):
1.  **Error Técnico (Falla de Datos):** Como informático, esta es la sospecha número uno. Es muy probable que el sistema que extrae los datos fallara a partir de mayo y estemos perdiendo la información de muchos días.
2.  **Problema de Negocio Real:** Si el sistema no falló, significa que el negocio dejó de operar normalmente (por falta de stock, caída de la página web o cierre temporal).

### Recomendación:
*   Revisar de inmediato la tabla de datos principal (`Fact_Pedidos_Clean`) para contar cuántas filas se registraron mes a mes y confirmar si es un error de la base de datos o un problema real de la empresa.

---

## 📁 Estructura del Proyecto

```
proyecto_datos_v1/
├── data/
│   ├── raw/                          # Datos originales sin procesar
│   │   ├── Fact_Pedidos.csv
│   │   ├── Dim_Clientes.csv
│   │   └── Dim_Materiales.csv
│   └── processed/                    # Datos limpios después del ETL
│       ├── Fact_Pedidos_Clean.csv
│       ├── Dim_Clientes_Clean.csv
│       └── Dim_Materiales_Clean.csv
├── notebooks/
│   ├── 1_analisis_exploratorio.ipynb # EDA inicial
│   └── 2_pipeline_limpieza.ipynb     # Proceso de limpieza (ETL)
├── pbix/
│   └── dashboard_v1.pbix             # Dashboard en Power BI
├── img/                              # Capturas y gráficos
├── INICIO.md                         # Este archivo - Guía de inicio
└── DOCUMENTACION_ETL.md              # Documentación técnica del ETL
```

---

## 📊 Detalles Técnicos

- **Modelo de Datos:** Esquema en estrella (Star Schema)
- **Herramientas:** Python (Pandas, NumPy), Jupyter, Power BI
- **Procesamiento:** Eliminación de duplicados, normalización de fechas, cálculo de montos
- **Validación:** Ver [DOCUMENTACION_ETL.md](DOCUMENTACION_ETL.md) para detalles completos

---

## 📝 Licencia

Este proyecto es de código abierto bajo licencia MIT.

---

**Autor:** Juaquin Carrillo (Ingeniero en Informática)  
**Última actualización:** Junio 2026
