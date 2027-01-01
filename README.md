# Predicción de la demanda energética en edificios municipales de Madrid

**Trabajo Fin de Máster** · Máster en Análisis y Visualización de Datos Masivos (Big Data)
**Autora:** Sheila Ferreiro · [LinkedIn](https://www.linkedin.com/in/sheila-ferreiro-924b73348/)

Proyecto de principio a fin con datos abiertos reales del Ayuntamiento de Madrid: exploración y limpieza de datos con problemas de calidad, creación de variables, comparación de seis modelos de predicción (estadístico, Machine Learning y Deep Learning), interpretación del mejor modelo con SHAP y visualizaciones interactivas.

## Resumen

- **Objetivo:** predecir el consumo eléctrico mensual de cada edificio municipal y comparar los modelos por precisión, coste de entrenamiento e interpretabilidad.
- **Datos:** 31.453 registros brutos de consumo por edificio y sensor (marzo de 2020 a diciembre de 2025) que, tras la limpieza, quedan en **11.440 registros edificio-mes de 241 edificios**.
- **Resultado principal:** XGBoost es el mejor modelo (**R² = 0,9291**; error medio de **3.405,63 kWh** por edificio y mes). Los modelos de árboles superan a LSTM y CNN-LSTM con este volumen de datos.
- **Interpretación (SHAP):** el consumo del mes anterior es la variable dominante, seguida de la media móvil de 3 meses y del consumo del mismo mes del año anterior. El modelo es sobre todo autorregresivo.

## Resultados

Partición temporal: entrenamiento de 2021-03 a 2023-12 (3.635 registros) y test de 2024-01 a 2025-12 (4.963 registros). Los primeros meses de cada edificio se pierden porque las variables de retardo necesitan historial (2.842 registros).

| Modelo | MAE (kWh) | RMSE (kWh) | R² | Tiempo (s) |
|---|---:|---:|---:|---:|
| ARIMA(1,1,1) (*) | 423.856,38 | 520.871,92 | -0,0145 | 0,08 |
| Random Forest | 3.430,79 | 6.811,23 | 0,9247 | 0,61 |
| Gradient Boosting | 3.456,18 | 6.751,73 | 0,9260 | 2,90 |
| **XGBoost** | **3.405,63** | **6.608,72** | **0,9291** | 0,28 |
| LSTM (**) | 8.751,06 | 12.550,76 | 0,7470 | 29,36 |
| CNN-LSTM (**) | 6.666,71 | 10.414,55 | 0,8258 | 12,94 |

(*) ARIMA se evalúa sobre la **serie agregada mensual** del total de edificios (70 meses; 46 de entrenamiento y 24 de test), con una predicción de 24 meses seguidos y sin componente estacional. Sus métricas **no son comparables** con las del resto, que se calculan por edificio y mes. Se incluye como referencia estadística.

(**) Las redes usan ventanas de 6 meses consecutivos por edificio (2.623 secuencias de entrenamiento y 4.574 de test), por lo que se evalúan sobre menos filas que los modelos de árboles (4.963). Los resultados de las redes pueden variar ligeramente entre ejecuciones.

### Interpretabilidad con SHAP (notebook 4)

El notebook 4 se ejecuta en Google Colab y **reentrena** el XGBoost con las mismas variables y parámetros (R² = 0,9309; MAE = 3.383,22 kWh; Colab con XGBoost 3.4.1). Por eso sus cifras pueden diferir ligeramente de las del notebook 3, que se ejecutó con XGBoost 3.2.0. Con la ejecución incluida en este repositorio:

| Variable | Peso en las predicciones |
|---|---:|
| Consumo del mes anterior (`CONSUMO_LAG1`) | 54,8 % |
| Media móvil de 3 meses (`MEDIA_MOVIL_3M`) | 21,2 % |
| Consumo del mismo mes del año anterior (`CONSUMO_LAG12`) | 7,2 % |
| Consumo de hace 2 meses (`CONSUMO_LAG2`) | 4,4 % |
| Componente cíclica del mes (seno) | 4,4 % |
| Componente cíclica del mes (coseno) | 3,3 % |

El resto de variables (distrito, tipo de edificio, año, mes, temporada y trimestre) suman menos del 5 %. Que una variable pese mucho en el modelo no implica que cause el consumo: SHAP explica cómo usa el modelo sus variables, no las causas reales.

## Datos

Fuente: [Portal de Datos Abiertos del Ayuntamiento de Madrid](https://datos.madrid.es).

| Fichero | Contenido | Tamaño | Uso |
|---|---|---|---|
| `consumo_energia_edificios.csv` | Consumo mensual por edificio y sensor (electricidad, reactiva y gas) | 31.453 filas × 20 columnas | Dataset principal (notebooks 1 y 2) |
| `20220408_DATOS_ABIERTOS_UNIDAD_LUMINOSA_.csv` | Catálogo geográfico de puntos de luz | 233.309 filas × 12 columnas | Solo exploración (notebook 1) |
| `CONSUMO Y GENERACIÓN_energía_Ayuntamiento de Madrid_2020.xlsx` | Consumo y generación de energía agregados por año | 170 filas × 8 columnas | Solo exploración (notebook 1) |

El portal **actualiza el dataset de consumo de forma continua**: versiones posteriores incluyen datos de 2026 y pueden dar resultados distintos. Este repositorio incluye la copia utilizada (hasta diciembre de 2025) para que los resultados sean reproducibles.

Problemas de calidad detectados y tratados:

- `CONSUMO` llega como texto en formato europeo (`3.382,00`) y con textos como «SIN DATOS O INFORMACIÓN INCOMPLETA» o «NO DATA»: 7.492 registros (23,82 %) quedan como nulos.
- Mezcla de tipos de energía y unidades (kWh de energía activa, kvarh de reactiva y m³ de gas). Solo se modela la energía eléctrica activa en kWh.
- 55 valores negativos y 1.150 ceros en todo el dataset; el identificador de edificio (`ID`) tiene un 62,82 % de nulos y `GRUPO` un 90,44 %; mayúsculas y minúsculas inconsistentes.

## Metodología

1. **Exploración (`01`)**: revisión de los tres datasets, calidad del dato, estacionalidad, distribución por tipo de edificio y análisis de nulos.
2. **Preprocesamiento (`02`)**:
   - Se parte de 31.453 registros y se filtra a energía activa en kWh (12.531 registros).
   - Se eliminan 3 valores negativos y se descartan 596 registros sin dato (no se imputan), quedando **11.932 registros a nivel sensor**.
   - Los ceros se conservan etiquetados.
   - Los valores extremos (338) se recortan con el umbral Q3 + 3·IQR = 98.997,82 kWh (winsorización).
   - Se agrega por edificio y mes: **11.440 registros, 241 edificios**.
   - Variables de calendario (mes en seno y coseno, trimestre, temporada), retardos de 1, 2 y 12 meses y media móvil de 3 meses (que no incluye el mes a predecir).
3. **Modelado (`03`)**: 12 variables de entrada y variable objetivo `CONSUMO_TOTAL`.
   - Random Forest (200 árboles), Gradient Boosting (300 árboles, tasa de aprendizaje 0,05, profundidad 4) y XGBoost (300 árboles, tasa 0,05, profundidad 5), con semilla fija.
   - ARIMA(1,1,1) tras comprobar con el test de Dickey-Fuller que la serie agregada no es estacionaria (p = 0,64).
   - LSTM y CNN-LSTM con ventana de 6 meses, estandarización ajustada solo con el entrenamiento y parada temprana.
4. **Interpretabilidad (`04`)**: valores SHAP sobre el XGBoost: importancia global, *beeswarm*, dependencia, casos individuales, por tipo de edificio y estacionalidad.
5. **Visualización (`05`)**: 8 gráficos interactivos con Plotly.

## Estructura del repositorio

```
├── 01_exploracion_datos.ipynb
├── 02_preprocesamiento.ipynb
├── 03_modelos.ipynb
├── 04_shap_google_colab.ipynb          # se ejecuta en Google Colab
├── 05_visualizacion_interactiva.ipynb
├── consumo_energia_edificios.csv
├── 20220408_DATOS_ABIERTOS_UNIDAD_LUMINOSA_.csv
├── CONSUMO Y GENERACIÓN_energía_Ayuntamiento de Madrid_2020.xlsx
├── data_clean/                          # datos procesados y tablas de resultados
├── img/                                 # figuras de los notebooks (las del notebook 4 empiezan por nb4_)
├── html/                                # visualizaciones interactivas
├── requirements.txt
└── README.md
```

## Cómo reproducirlo

```bash
git clone https://github.com/sheilaferreiro/TFM_Demanda_Energetica_Madrid.git
cd TFM_Demanda_Energetica_Madrid
python -m venv .venv && source .venv/bin/activate   # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

1. Ejecuta los notebooks **01, 02 y 03 en orden** desde la raíz del repositorio. Leen los tres ficheros de datos por su nombre, sin carpeta, y escriben en `data_clean/` e `img/`.
2. **Notebook 04 (Google Colab):** súbelo a Colab y, cuando lo pida, sube `data_clean/edificios_modelo.csv`. Al terminar, descarga `img_shap.zip` (figuras) y `data_clean/shap_importancia.csv` desde el panel de archivos de Colab, y cópialos al repositorio.
3. **Notebook 05:** necesita `data_clean/shap_importancia.csv` del paso anterior para el gráfico de importancia SHAP.

Los notebooks 01 a 04 se ejecutaron con Python 3.12.4 y el notebook 05 con Python 3.10.20. Versiones principales: pandas 2.3.3, NumPy 1.26.4, XGBoost 3.2.0, TensorFlow 2.20.0 y Plotly 6.7.0.

## Visualizaciones interactivas

Los HTML de `html/` se pueden abrir en el navegador (con GitHub Pages activado):

- [Serie temporal agregada](https://sheilaferreiro.github.io/TFM_Demanda_Energetica_Madrid/html/01_serie_temporal_agregada.html)
- [Consumo por tipo de edificio y año](https://sheilaferreiro.github.io/TFM_Demanda_Energetica_Madrid/html/02_consumo_por_tipo_edificio.html)
- [Estacionalidad por tipo de edificio](https://sheilaferreiro.github.io/TFM_Demanda_Energetica_Madrid/html/03_estacionalidad_por_tipo.html)
- [Real vs predicho](https://sheilaferreiro.github.io/TFM_Demanda_Energetica_Madrid/html/04_real_vs_predicho.html)
- [Top 10 edificios por consumo](https://sheilaferreiro.github.io/TFM_Demanda_Energetica_Madrid/html/05_serie_top10_edificios.html)
- [Importancia SHAP](https://sheilaferreiro.github.io/TFM_Demanda_Energetica_Madrid/html/06_shap_importancia.html)
- [Comparativa de modelos](https://sheilaferreiro.github.io/TFM_Demanda_Energetica_Madrid/html/07_comparativa_modelos.html)
- [Mapa de calor por distrito y mes](https://sheilaferreiro.github.io/TFM_Demanda_Energetica_Madrid/html/08_heatmap_distrito_mes.html)

## Limitaciones y notas

- **Horizonte de un mes.** El modelo predice el mes siguiente usando el consumo real de los meses anteriores. No es una predicción a varios meses vista.
- **Sin variables externas.** No se usan meteorología, festivos, ocupación ni superficie de los edificios. El modelo extrapola el consumo reciente, pero no explica por qué cambia.
- **Periodo atípico.** El histórico incluye 2020 y 2021, afectados por la pandemia.
- **Sin línea base ingenua.** No se ha medido cuánto mejora XGBoost frente a repetir el consumo del mes anterior.
- **Comparación entre modelos no homogénea.** ARIMA se evalúa sobre la serie agregada y las redes sobre menos filas que los árboles (ver notas bajo la tabla de resultados).
- **Validación y ajuste.** Una única partición temporal e hiperparámetros fijados manualmente, sin búsqueda ni validación cruzada. En las redes, la validación de la parada temprana es el último 15 % del conjunto de entrenamiento, que no es una validación estrictamente temporal.
- **Valores extremos.** El umbral se calcula con todo el conjunto de datos (con solo el entrenamiento sería 99.820,81 kWh, un 0,8 % de diferencia) y es global, no por edificio.
- **Nulos descartados, no imputados.** Si en un mes falta algún sensor de un edificio, su consumo mensual suma solo los sensores con dato.
- **Retardos por posición de fila.** Se calculan sobre las filas consecutivas de cada edificio; no se ha comprobado si hay meses ausentes en las series.
- **Variable `AÑO`.** En el test toma valores que el modelo no vio al entrenar; SHAP le asigna un peso bajo (0,77 %).
- **SHAP y versiones.** Ver la nota del apartado de interpretabilidad: el notebook 4 reentrena el modelo en Colab.

## Datos y licencia

Datos del [Portal de Datos Abiertos del Ayuntamiento de Madrid](https://datos.madrid.es). Consulta las condiciones de reutilización del portal y cita la fuente si reutilizas los datos.

## Uso de IA generativa

El código se desarrolló con asistencia de IA generativa (Claude, de Anthropic) a partir de las referencias y las decisiones metodológicas del TFM. He revisado y ejecutado los notebooks y soy responsable de los resultados y de su interpretación. La revisión final del repositorio (coherencia de las cifras, limitaciones y ausencia de datos personales) también se hizo con asistencia de IA.

## Summary (EN)

End-to-end forecasting project on open data from the Madrid City Council: data cleaning, feature engineering and a comparison of six models (ARIMA, Random Forest, Gradient Boosting, XGBoost, LSTM, CNN-LSTM) to predict monthly electricity consumption of 241 municipal buildings. XGBoost performs best (R² = 0.929, MAE ≈ 3,406 kWh), and SHAP shows that last month's consumption drives most of the prediction. Includes interactive Plotly visualizations. Python, pandas, scikit-learn, XGBoost, TensorFlow, SHAP, Plotly.
