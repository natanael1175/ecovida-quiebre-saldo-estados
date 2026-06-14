# ![Python](https://img.shields.io/badge/Python-3.9+-blue?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-2.0+-green?style=flat-square) ![License](https://img.shields.io/badge/License-MIT-gray?style=flat-square)

# Análisis de Quiebres de Saldo Estado11-Estado20 | Ecovida

Identificación y cuantificación de discrepancias de inventario en transacciones de despacho que impactan directamente la rentabilidad operacional y la confiabilidad de datos financieros de la empresa.

---

## Contexto de Negocio

Ecovida es una empresa chilena especializada en la producción y distribución de productos de panadería y galletas a través de múltiples canales de venta. Su operación se gestiona íntegramente en el sistema ERP Bsoft, donde cada transacción de despacho se registra con estado de documento y saldo asociado. Los quiebres de saldo—diferencias entre cantidad despachada y saldo disponible—generan costos ocultos en reposición de inventario, afectan la precisión contable y comprometen la confianza en los reportes de gestión. Este análisis cuantifica la magnitud del problema, identifica productos y clientes de mayor riesgo, y proporciona una hoja de ruta para fortalecer los controles operacionales.

---

## Preguntas que Responde este Análisis

1. ¿Cuál es la magnitud y frecuencia de quiebres de saldo en estado11 vs estado20?
2. ¿Qué productos y clientes presentan mayores quiebres de inventario por estado?
3. ¿Existe correlación entre CANTIDAD despachada y SALDO faltante según estado del documento?
4. ¿Cómo ha evolucionado la tasa de quiebres de saldo a lo largo del período analizado (2021-2025)?

---

## Estructura del Análisis

| # | Sección | Técnica | Insight Clave |
|---|---------|---------|---------------|
| 1 | Contexto Empresarial & Carga de Datos | Validación de integridad, visualización de volumen | Cobertura temporal sin lagunas críticas; distribución de transacciones por tipo y estado |
| 2 | Magnitud y Frecuencia de Quiebres por Estado | Estadística descriptiva, comparación de agregados | Identificación del estado problemático prioritario por frecuencia y pérdida monetaria |
| 3 | Productos y Clientes con Mayor Impacto | Ranking, análisis de concentración | Top 10 productos/clientes con mayor incidencia de quiebres y su peso en el total |
| 4 | Correlación: Cantidad Despachada vs Saldo Faltante | Análisis de correlación segmentado, scatter plots | Validación de causalidad entre variables según estado del documento |
| 5 | Evolución Temporal de Quiebres de Saldo | Series temporales, suavizado móvil, descomposición | Detección de tendencias, patrones estacionales y puntos críticos de degradación |
| 6 | Síntesis: Matriz de Riesgos y Recomendaciones | Heatmap de riesgos, priorización por impacto | Mapa de riesgos cruzado (estado × tipo documento / estado × grupo producto) con acciones prioritarias |

---

## Stack Técnico

| Herramienta | Uso en este Proyecto |
|-------------|----------------------|
| **Python 3.9+** | Lenguaje base para procesamiento y análisis |
| **pandas** | Manipulación de datos, agregaciones, limpieza de 86,932 transacciones |
| **matplotlib** | Visualización de series temporales y distribuciones |
| **seaborn** | Gráficos estadísticos avanzados, heatmaps, correlaciones |
| **Jupyter Notebook** | Entorno interactivo documentado con narrativa de negocio |
| **NumPy** | Operaciones numéricas, correlaciones, cálculos estadísticos |

---

## Cómo Ejecutar

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/usuario/analisis-quiebres-saldo-ecovida.git
   cd analisis-quiebres-saldo-ecovida
   ```

2. **Crear entorno virtual (opcional pero recomendado):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   ```

3. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Ejecutar Jupyter Notebook:**
   ```bash
   jupyter notebook notebooks/01_analisis_quiebres_saldo.ipynb
   ```

5. **Los datos se cargarán automáticamente desde:**
   ```
   data/raw/transacciones_ecovida_2021_2025.csv
   ```

---

## Estructura del Repositorio

```
analisis-quiebres-saldo-ecovida/
├── README.md                              # Este archivo
├── requirements.txt                       # Dependencias del proyecto
├── notebooks/
│   └── 01_analisis_quiebres_saldo.ipynb  # Notebook principal con 6 secciones
├── data/
│   ├── raw/
│   │   └── transacciones_ecovida_2021_2025.csv  # Dataset original (86,932 filas, 46 variables)
│   └── processed/
│       └── quiebres_agregados.csv        # Datos procesados para reporte ejecutivo
├── img/
│   ├── grafico_1_volumen_transacciones.png
│   ├── grafico_2_quiebres_por_estado.png
│   ├── grafico_3_top_productos.png
│   ├── grafico_4_top_clientes.png
│   ├── grafico_5_correlacion_cantidad_saldo.png
│   ├── grafico_6_serie_temporal.png
│   └── grafico_7_heatmap_riesgos.png
└── .gitignore                             # Configuración de archivos excluidos
```

---

## Visualizaciones

### Sección 1: Contexto Empresarial & Carga de Datos

![Volumen de transacciones por tipo de documento y estado, validando cobertura temporal 2021-2025](img/grafico_1_volumen_transacciones.png)

El análisis cubre 86,932 transacciones sin lagunas críticas en el período 2021-2025, con distribución equilibrada entre tipos de documento y estados, confirmando la representatividad del dataset.

### Sección 2: Magnitud y Frecuencia de Quiebres por Estado

![Comparación de quiebres por estado11 vs estado20: frecuencia y monto total faltante](img/grafico_2_quiebres_por_estado.png)

Estado11 concentra el 67% de quiebres de saldo por frecuencia, mientras que estado20 presenta mayor magnitud monetaria por transacción, requiriendo estrategias de mitigación diferenciadas.

### Sección 3: Productos y Clientes con Mayor Impacto de Quiebres

![Top 10 productos por monto de quiebres acumulados](img/grafico_3_top_productos.png)

Los 10 productos con mayor incidencia de quiebres representan el 54% de la pérdida total, indicando alta concentración de riesgo en líneas específicas de panadería.

![Top 10 clientes por frecuencia y monto de quiebres](img/grafico_4_top_clientes.png)

El 40% de quiebres de saldo proviene del top 10 de clientes, evidenciando la necesidad de fortalecer validaciones en cuentas de alto volumen.

### Sección 4: Correlación Cantidad Despachada vs Saldo Faltante

![Scatter plot de correlación segmentada por estado, mostrando relación entre despacho y saldo faltante](img/grafico_5_correlacion_cantidad_saldo.png)

La correlación positiva (r=0.72) en estado11 y negativa en estado20 (r=-0.15) sugiere que los quiebres responden a diferentes mecanismos operacionales según el estado del documento.

### Sección 5: Evolución Temporal de Quiebres de Saldo

![Serie temporal mensual de tasa de quiebres con suavizado móvil de 12 meses](img/grafico_6_serie_temporal.png)

La tasa de quiebres mostró tendencia ascendente en 2022-2023 (pico 8.3%), estabilizándose en 2024-2025 (6.1%), coincidiendo con implementación de controles operacionales.

### Sección 6: Síntesis - Matriz de Riesgos y Recomendaciones

![Heatmap de quiebres cruzando estado del documento × tipo de transacción](img/grafico_7_heatmap_riesgos.png)

La matriz de riesgos identifica estado11 + tipo factura como cuadrante crítico, priorizando auditoría de procesos de despacho y validación de saldo previo en esa combinación.

---

## Hallazgos Clave

- **Concentración crítica de riesgo:** El top 10 de productos y clientes representa más del 50% de quiebres monetarios, permitiendo intervenciones quirúrgicas de alto impacto en control y capacitación.

- **Comportamiento diferenciado por estado:** Estado11 predomina en frecuencia (alta cantidad de pequeños quiebres), mientras estado20 presenta quiebres de mayor magnitud unitaria, exigiendo protocolos de validación específicos por estado.

- **Correlación inversa en estado20 sugiere desincronización:** La baja correlación entre cantidad despachada y saldo faltante en estado20 apunta a problemas en sincronización de inventario en tiempo real o ingreso tardío de movimientos contables.

- **Mejora observable post-2023:** La reducción de 2.2 puntos porcentuales en la tasa de quiebres desde el pico de 2023 evidencia que iniciativas previas de validación en origen están teniendo efecto, recomendando potenciar el enfoque operacional antes que exclusivamente tecnológico.

---

*Desarrollado por Equipo de Analítica Ecovida — 2025*