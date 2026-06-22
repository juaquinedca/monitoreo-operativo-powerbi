# Documentación Técnica: Limpieza y Modelado de Datos (ETL)

**Proyecto:** Dashboard de Monitoreo de Pedidos  
**Tecnologías:** Python (Pandas), SQL, Power BI (Power Query / DAX)  
**Autor:** Juaquin Carrillo

---

## 1. El Problema (Datos Iniciales Sucios)

Las bases de datos originales venían desordenadas y con errores que impedían cruzarlas bien:
*   **Texto sucio:** Las tablas de clientes y materiales tenían duplicados, espacios de más y errores de escritura.
*   **Fechas rotas:** La columna de fechas venía como texto, lo que impedía armar la línea de tiempo.
*   **Montos inflados (Error clave):** El sistema de origen usaba puntos para los decimales (ej: *100.50*), pero Power BI lo leía como separador de miles (*10.050*), multiplicando los ingresos reales por cien.

---

## 2. La Solución (Limpieza y Transformación)

Creamos un proceso de limpieza con **Python** y **Power Query** para generar tablas limpias (con el sufijo `_Clean`).

### A. Tablas de Clientes y Materiales
*   Se eliminaron todas las filas repetidas dejando IDs únicos.
*   Se borraron los espacios en blanco innecesarios y se unificaron los nombres de las regiones.

### B. Tabla de Pedidos (`Fact_Pedidos_Clean`)
*   **Fechas:** Se cambió el formato de texto a "Fecha" real para activar el filtro deslizante.
*   **Arreglo de montos:** Se cambió la configuración regional a "Inglés (EE.UU.)" en Power Query. Así el sistema reconoció el punto correctamente como decimal y los montos volvieron a la realidad.
*   **Valores vacíos:** Los estados de pedido que venían en blanco se etiquetaron por defecto para no perder la venta.

---

## 3. Modelo de Datos (Diseño en Estrella)

Para que el reporte cargue rápido, se ordenaron las tablas limpias en un **Modelo en Estrella**:
*   **Tabla de Hechos:** `Fact_Pedidos_Clean` (Contiene los números de ventas y cantidades).
*   **Tablas de Dimensiones:** `Dim_Clientes_Clean` y `Dim_Materiales_Clean` (Detalles de clientes y productos).
*   **Relaciones:** Conectadas mediante llaves (`ID_Cliente` e `ID_Material`) con relaciones de **1 a Varios (1:*)**.

![Modelo en Estrella - Relaciones de Tablas](img/modelo_estrella.png)

---

## 4. Métricas Creadas (DAX)

Creamos una tabla llamada `_Medidas` con las fórmulas clave del negocio:
1.  **Ingresos Totales:** Suma del dinero real de las ventas.
2.  **% Ventas Efectivas:** Divide los pedidos "Entregados" por el total general, calculando de forma automática el **69,94%** de efectividad del dashboard.

![Métricas y Fórmulas DAX](img/dax_medidas.png)

---

## 5. Conclusión Técnica

*   **Los datos primero:** Un diseño bonito no sirve si los montos están inflados o duplicados. Arreglar los decimales y las fechas fue lo más importante.
*   **Velocidad:** El modelo en estrella evita que el reporte sea pesado y hace que los filtros respondan al instante cuando el usuario hace clic.

![Vista Final del Dashboard](img/dashboard_final.png)
