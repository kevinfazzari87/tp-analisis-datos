# TP INTEGRADOR - Herramientas Básicas para el Analisis de Datos

# Análisis Climático y Ambiental en Ciudades Latinoamericanas (2020-2024)

Este proyecto marca un primer recorrido práctico aplicando herramientas de análisis de datos sobre registros meteorológicos (temperatura, precipitaciones y velocidad del viento) y de monitoreo de la calidad del aire en distintas ciudades latinoamericanas.

A partir de los archivos originales, se practicó la limpieza y transformación de tablas en Google Colab, la organización en un esquema relacional, la generación de gráficos y la construcción de un dashboard en Power BI.

## Objetivo del proyecto
- Comenzar a utilizar herramientas fundamentales de análisis de datos (`Python`, `Google Colab`, `Power BI` y `GitHub`) en un flujo de trabajo completo.
- Aplicar técnicas básicas de limpieza, agrupamiento y cruce de tablas con `pandas` sobre datos climáticos, geográficos y de calidad del aire.
- Comunicar los resultados mediante gráficos exportados y realizar un dashboard en Power BI.

## Dataset utilizado
- **Fuente:** Latin America Weather and Air Quality Data (Kaggle)
- **Formato:** `.csv` (2 archivos originales: `LA_daily_climate.csv` y `LA_daily_air_quality.csv`)

| Archivo | Filas | Columnas |
| :--- | :---: | :---: |
| `LA_daily_climate.csv` | 31.440 | 14 |
| `LA_daily_air_quality.csv` | 12.640 | 9 |

## Herramientas utilizadas
- **Python** (`pandas`, `matplotlib`, `seaborn`, `plotly`)
- **Google Colab**
- **Power BI**
- **GitHub**

## Principales hallazgos
- Entre el `01/01/2020` y el `20/04/2024`, se determinaron qué ciudades registraron la **temperatura máxima** más alta y en qué día se registraron dichas temperaturas.
- En Buenos Aires, entre el `01/09/2022` y el `31/03/2024`, se determinaron en qué meses del año se registraron los niveles más altos de **PM2.5**.
- En Buenos Aires, entre el `01/09/2022` y el `31/03/2024`, se determinó cómo cambia el nivel promedio de **PM2.5** y **PM10** en los días con lluvia frente a los días sin lluvia, y se analizó si existe alguna relación entre los datos.

## Dashboard
![Vista previa del dashboard en Power BI](figs/dashboard_preview.png)

El archivo editable del tablero (`.pbix`) se encuentra en [`dashboard/`](dashboard/).

## Estructura del proyecto
- `data/` → datasets limpios (`dataframe_1_limpio.csv`, `dataframe_2_limpio.csv`, `tabla_geografica.csv`)
- `notebooks/` → [`tp_integrador.ipynb`](notebooks/tp_integrador.ipynb)
- `figs/` → gráficos exportados y captura del tablero (`.png`)
- `dashboard/` → tablero de Power BI (`.pbix`)

## Licencia y autoría
© 2026 - Proyecto académico realizado por Kevin Fazzari  
Licencia: Creative Commons Attribution 4.0
