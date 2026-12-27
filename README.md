# TP INTEGRADOR - Herramientas Básicas para el Analisis de Datos

# Análisis Climático y Ambiental en Ciudades Latinoamericanas (2020-2024)

Este proyecto marca un primer recorrido práctico aplicando herramientas de análisis de datos sobre registros meteorológicos (temperatura, precipitaciones y velocidad del viento) y de monitoreo de la calidad del aire en distintas ciudades latinoamericanas.

A partir de los archivos originales, se practicó la limpieza y transformación de tablas en Google Colab, la organización en un esquema relacional, la generación de gráficos y la construcción de un dashboard en Power BI.

## 1. Objetivo del proyecto
- Comenzar a utilizar herramientas fundamentales de análisis de datos (`Python`, `Google Colab`, `Power BI` y `GitHub`) en un flujo de trabajo completo.
- Aplicar técnicas básicas de limpieza, agrupamiento y cruce de tablas con `pandas` sobre datos climáticos, geográficos y de calidad del aire.
- Comunicar los resultados mediante gráficos exportados y realizar un dashboard en Power BI.

## 2. Introducción Teórica

Latinoamérica es una de las regiones más urbanizadas del planeta, donde cerca del 80 % de la población reside en centros urbanos sometidos a una intensa presión por el transporte, la industria y la quema de biomasa. A esta dinámica se suma una marcada vulnerabilidad frente a eventos climáticos extremos —como olas de calor y sequías prolongadas— que alteran el comportamiento de la atmósfera y condicionan directamente la calidad del aire: mientras las altas temperaturas y la falta de lluvias favorecen la acumulación de material particulado (PM₂.₅ y PM₁₀) y gases contaminantes, las precipitaciones y el viento actúan como mecanismos naturales de dispersión.

  Analizar el clima y la contaminación atmosférica de forma conjunta resulta fundamental debido a su impacto directo en la salud pública y la planificación urbana. De acuerdo con la Organización Panamericana de la Salud (OPS/OMS), la mala calidad del aire constituye el principal riesgo ambiental para la población de las Américas, asociándose con enfermedades respiratorias y cardiovasculares graves cuando se superan los umbrales recomendados. En este escenario, el estudio basado en datos históricos permite identificar patrones estacionales, detectar picos críticos y comprender cómo las variables meteorológicas mitigan o agravan la exposición urbana a los contaminantes.


En este proyecto se realizará un estudio ambiental y climático a partir de dos datasets que contienen datos de las siguientes ciudades de Latinoamerica:</p>

  1. Argentina - Buenos Aires<br>
  2. Bolivia - Sucre<br>
  3. Brazil - Brasilia<br>
  4. Chile - Santiago<br>
  5. Colombia - Bogota<br>
  6. Costa Rica - San Jose<br>
  7. Cuba - Havana<br>
  8. Dominican Republic - Santo Domingo<br>
  9. Ecuador - Quito<br>
  10. El Salvador - San Salvador<br>
  11. Guatemala - Guatemala City<br>
  12. Haiti - Port-au-Prince<br>
  13. Honduras - Tegucigalpa<br>
  14. Mexico - Mexico City<br>
  15. Nicaragua - Managua<br>
  16. Panama - Panama City<br>
  17. Paraguay - Asuncion<br>
  18. Peru - Lima<br>
  19. Uruguay - Montevideo<br>
  20. Venezuela - Caracas

A continuación se detalla una breve definición de cada parámetro medido en el estudio ambiental y sus valores normales:

  • <strong>El PM₁₀</strong> (material particulado grueso) es una mezcla de partículas sólidas y gotas líquidas suspendidas en el aire con un diámetro igual o inferior a 10 micrómetros (unas comics cinco a siete veces más delgadas que un cabello humano). Debido a su tamaño microscópico, pueden ser inhaladas y llegar hasta las vías respiratorias superiores y los pulmones, afectando la calidad del aire y la salud. La Organización Mundial de la Salud (OMS) recomienda no superar una media de 45 µg/m³ en 24 horas y 15 µg/m³ como promedio anual.

  • <strong>El PM₂.₅</strong> (material particulado fino) son partículas microscópicas sólidas o líquidas suspendidas en el aire con un diámetro igual o inferior a 2,5 micrómetros —unas 30 veces más delgadas que un cabello humano. A diferencia del PM10, su tamaño diminuto les permite evadir los filtros naturales de las vías respiratorias, penetrar hasta los alvéolos pulmonares e ingresar directamente al torrente sanguíneo, por lo que representan el mayor riesgo para la salud entre los contaminantes atmosféricos. La OMS establece como guía máxima 15 µg/m³ en un promedio de 24 horas y 5 µg/m³ como media anual.

  • <strong>El monóxido de carbono (CO)</strong> es un gas incoloro, inodoro e insípido que se produce por la combustión incompleta de combustibles fósiles y biomasa (motores de vehículos, calefones, estufas, incendios). En el aire ambiente exterior, se considera seguro cuando no supera los 4 mg/m³ (4000 µg/m³ ) en un promedio de 24 horas. A diferencia del material particulado, el CO pasa de los pulmones a la sangre y se une a la hemoglobina, reduciendo la capacidad del organismo para transportar oxígeno a los órganos vitales.

  • <strong>El dióxido de nitrógeno ($NO₂$)</strong> es un gas tóxico e irritante de color marrón rojizo que se forma principalmente por la quema de combustibles fósiles a altas temperaturas. En las ciudades, es uno de los indicadores más directos de la contaminación provocada por el tráfico vehicular. Además de dañar directamente el sistema respiratorio, el $NO₂$ reacciona en la atmósfera con la luz solar para formar ozono troposférico ($O₃$) y lluvia ácida, y contribuye a la creación de partículas finas (PM₂.₅).

  • <strong>El sulfuro de hidrógeno ($H₂S$)</strong>, también conocido como ácido sulfhídrico o "gas de alcantarilla", es un gas incoloro, inflamable y altamente tóxico que se reconoce fácilmente en bajas concentraciones por su característico olor a huevo podrido. A diferencia de los contaminantes urbanos ligados al tránsito (como el $NO₂$ o el $CO$), el $H_2S$ se origina principalmente por la de composición bacteriana de materia orgánica en ausencia de oxígeno y por actividad geotérmica o industrial. Para calidad del aire ambiente, las guías de la OMS establecen un límite de 150 µg/m³ (0,1 ppm) en 24 horas para prevenir daño ocular, y 7 µg/m³ en 30 minutos para evitar molestias por olores.
  
  • <strong>El ozono troposférico ($O₃$)</strong> (ozono a nivel del suelo) es un gas contaminante secundario e ingrediente principal del smog fotoquímico. A diferencia del ozono estratosférico que nos protege de los rayos ultravioleta, en la superficie resulta irritante y nocivo para la salud respiratoria y la vegetación. No se emite directamente por los tubos de escape, sino que se forma cuando los óxidos de nitrógeno ($NOₓ$) y los compuestos orgánicos volátiles (COV) reaccionan bajo la radiación solar. Las guías de la OMS establecen como límite máximo 100 µg/m³ en un promedio diario de 8 horas, y 60 µg/m³ como promedio en temporada alta (los seis meses consecutivos de mayor concentración).

## 3. Dataset utilizado
- **Nombre / fuente:** Latin America Weather and Air Quality Data / Kaggle
- **Link de descarga:** https://www.kaggle.com/datasets/anycaroliny/latin-america-weather-and-air-quality-data
- **Formato:** `.csv` (2 archivos LA_daily_climate.csv and LA_daily_air_quality.csv)
- **Diccionario de data set con unidades** :

Archivo 1: LA_daily_climate.csv

| Variable | Tipo | Descripción |
|---|---|---|
| country | Texto | Nombre del país. |
| city | Texto | Nombre de la ciudad. |
| date | Fecha | Fecha entre 01/01/2020 y 20/04/2024. Frecuencia: Diaria. |
| latitude | Numérico Flotante | Coordenada de latitud (grados). |
| longitude | Numérico Flotante | Coordenada de longitud (grados). |
| temperature_2m_max | Numérico Flotante | Temperatura máxima medida a 2 metros de la superficie (°C). |
| temperature_2m_min | Numérico Flotante | Temperatura mínima medida a 2 metros de la superficie (°C). |
| temperature_2m_mean | Numérico Flotante | Temperatura promedio medida a 2 metros de la superficie (°C). |
| apparent_temperature_max | Numérico Flotante | Sensación térmica máxima medida a 2 metros de la superficie (°C). |
| apparent_temperature_min | Numérico Flotante | Sensación térmica mínima medida a 2 metros de la superficie (°C). |
| apparent_temperature_mean | Numérico Flotante | Sensación térmica promedio medida a 2 metros de la superficie (°C). |
| precipitation_sum | Numérico Flotante | Precipitación total (mm). |
| wind_speed_10m_max | Numérico Flotante | Velocidad máxima del viento a 10 metros de altura (km/h). |
| et0_fao_evapotranspiration | Numérico Flotante | Cantidad total de agua que vuelve a la atmósfera desde una superficie cubierta de vegetación estándar (mm/día). |

Archivo 2: LA_daily_air_quality.csv

| Variable | Tipo | Descripción |
|---|---|---|
| date| Fecha | Fecha entre 29/07/2022 y 20/04/2024. Frecuencia: Diaria. |
| latitude | Numérico Flotante | Coordenada de latitud (grados). |
| longitude | Numérico Flotante | Coordenada de longitud (grados). |
| pm10 | Numérico Flotante | Material Particulado de diámetro aerodinámico menor o igual a 10 micrómetros (µg/m³). |
| pm2_5 | Numérico Flotante | Material Particulado de diámetro aerodinámico menor o igual a 2,5 micrómetros (µg/m³). |
| carbon_monoxide | Numérico Flotante | Concentración de Monóxido de Carbono (µg/m³) |
| nitrogen_dioxide | Numérico Flotante | Concentración de Dioxido de Nitrogeno (µg/m³). |
| sulphur_dioxide | Numérico Flotante | Concentración de Sulfuro de Hidrógeno (µg/m³). |
| ozone | Numérico Flotante | Concentración de Ozono (µg/m³). |

- **Cantidad de filas y columnas:**
  
| Archivo | Filas | Columnas |
| :--- | :---: | :---: |
| `LA_daily_climate.csv` | 31.440 | 14 |
| `LA_daily_air_quality.csv` | 12.640 | 9 |

## 4. Herramientas utilizadas
- **Python** (`pandas`, `matplotlib`, `seaborn`, `plotly`)
- **Google Colab**
- **Power BI**
- **GitHub**

## 5. Principales hallazgos
- Entre el `01/01/2020` y el `20/04/2024`, se determinaron qué ciudades registraron la **temperatura máxima** más alta y en qué día se registraron dichas temperaturas.
- En Buenos Aires, entre el `01/09/2022` y el `31/03/2024`, se determinaron en qué meses del año se registraron los niveles más altos de **PM₂.₅**.
- En Buenos Aires, entre el `01/09/2022` y el `31/03/2024`, se determinó cómo cambia el nivel promedio de **PM₂.₅** y **PM₁₀** en los días con lluvia frente a los días sin lluvia, y se analizó si existe alguna relación entre los datos.

## 6. Dashboard

<img width="1340" height="742" alt="Dashboard - TP" src="https://github.com/user-attachments/assets/d042d88f-dadd-4dc5-96b4-adaf8fa31c26" />

Este dashboard interactivo en Power BI analiza la evolución de la calidad del aire (para el contaminante seleccionado) y las variables meteorológicas en ciudades latinoamericanas entre septiembre de 2022 y marzo de 2024, contrastando las mediciones reales con los umbrales recomendados por la Organización Mundial de la Salud (OMS).

### - Segmentadores de Datos (Panel Superior Izquierdo)

Permiten filtrar dinámicamente todo el reporte:
• Ciudad: Menú desplegable para seleccionar la ubicación a analizar.
• Fecha: Control deslizante para seleccionar el rango temporal (entre 01/09/2022 y 31/03/2024).
• Contaminante: Botonera interactiva (CO, NO₂, O₃, PM₁₀, PM₂.₅ y SO₂) que actualiza la serie temporal inferior según el parámetro seleccionado.

### - Tarjetas de KPIs y Referencias OMS (Panel Superior Derecho)

Muestran los valores promedio de los seis contaminantes (μg/m³) para la ciudad y el período filtrados, acompañados de su valor guía de la OMS.

### - Evolución Temporal del Contaminante (Gráfico Central Izquierdo)

• Concentración vs. Límite OMS por Fecha: Serie diaria que compara la concentración del contaminante elegido (en azul) contra la línea constante del umbral máximo recomendado por la OMS. Permite detectar picos estacionales y verificar si hubo excedencias puntuales.

### - Variables Meteorológicas (Gráficos Restantes)

Sirven para correlacionar el comportamiento de los contaminantes con las condiciones climáticas:

• Temperatura Promedio por Fecha (°C): Muestra la estacionalidad térmica.

• Precipitación Total por Fecha (mm): Permite observar los eventos de lluvia, que actúan como mecanismo de limpieza o "lavado" atmosférico de material particulado y gases.

• Velocidad del Viento por Fecha (km/h): Indica la capacidad de dispersión de los contaminantes; días con vientos bajos suelen coincidir con acumulación de poluentes en superficie.

## 7. Estructura del proyecto
- `data/` → datasets limpios (`dataframe_1_limpio.csv`, `dataframe_2_limpio.csv`, `tabla_geografica.csv`)
- `notebooks/` → [`tp_integrador.ipynb`](notebooks/tp_integrador.ipynb)
- `figs/` → gráficos exportados y captura del tablero (`.png`)
- `dashboard/` → tablero de Power BI (`.pbix`)

## 8. Licencia y autoría
© 2026 - Proyecto académico realizado por Kevin Fazzari  
Licencia: Creative Commons Attribution 4.0
