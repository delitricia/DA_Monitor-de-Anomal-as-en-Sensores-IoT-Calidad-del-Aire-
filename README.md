# IoT Sensor Anomaly Monitoring – Air Quality Analysis

[English](#english) | [Español](#español)

---

# English
## 1. Project Overview

A **Data Analysis project** focused on monitoring air quality using IoT sensor data.

The objective is to analyze fine particulate matter (PM2.5) measurements, validate data quality, calculate statistical indicators, and identify potential anomalies and elevated pollution levels.
**Note:** This project uses synthetic data for demonstration and educational purposes. The dataset does not originate from real sensors or represent actual environmental measurements.


## 2. Analysis Objectives

- Validate and clean sensor readings.
- Identify invalid records and potential technical errors.
- Calculate average PM2.5 concentrations per sensor.
- Detect and classify environmental alerts.
- Compare results across different locations.


## 3. Dataset

Synthetic dataset consisting of 12 records from 1 day in three sensors:

| Sensor | Location | Records |
|---|---|---:|
| S_NORTE | North | 4 |
| S_SUR | South | 4 |
| S_CENTRO | Center | 4 |


**Main variables:**

- `sensor_id`: sensor identifier.
- `hora`: measurement timestamp.
- `pm25`: PM2.5 particulate matter concentration (µg/m³).



## 4. Methodology

The analysis follows three main steps:

### 4.1. Data Validation

Sensor readings are reviewed to identify missing or invalid values.

- Null values are excluded.
- Negative values are considered invalid.
- Only valid measurements are used in subsequent calculations.

**Validation criteria:**

$$
\text{Valid Reading} =
\begin{cases}
\text{Yes}, & PM2.5 \geq 0 \\
\text{No}, & PM2.5 < 0 \text{ or null}
\end{cases}
$$

A Python function, `validacion_lecturas()`, was developed to automate the validation process and separate valid readings from invalid ones.

### 4.2. Average PM2.5 Calculation

The average PM2.5 concentration is calculated for each sensor by adding its valid measurements and dividing the result by the number of valid readings.

**Calculation:**

$$
\text{Average} =
\frac{\text{Sum of Valid Readings}}
{\text{Number of Valid Readings}}
$$

This helps compare pollution levels across different locations.

A Python function, `promedio_zona()`, was created to automate the average calculation for each sensor.

### 4.3. Environmental Alert Detection

Measurements are compared against predefined thresholds:

**Alert Classification:**

$$
\text{Alert Level} =
\begin{cases}
\text{No Alert}, & PM2.5 \leq 50 \\
\text{Moderate}, & 50 < PM2.5 \leq 75 \\
\text{Critical}, & PM2.5 > 75
\end{cases}
$$

A Python function, `alerta_ambiental()`, was developed to automatically identify measurements exceeding these thresholds and classify the corresponding alerts.

This classification helps identify unusually high pollution measurements that may require further investigation.


## 5. Results

### Data Quality

| Metric | Result |
|---|---:|
| Total records | 12 |
| Valid records | 10 |
| Invalid records | 2 |
| Invalid records percentage | 16.67% |


### Average PM2.5 by Sensor

| Sensor | Average (µg/m³) |
|---|---:|
| S_NORTE | 66.62 |
| S_SUR | 19.75 |
| S_CENTRO | 58.17 |

**Notes:**

> **S_NORTE:** The high average is influenced by an unusually high reading (185 µg/m³), compared to the other measurements (28 and 21 µg/m³). This could indicate a temporary pollution spike or a potential sensor malfunction.

> **S_SUR:** The low average could indicate relatively good air quality. However, it may also be influenced by a potential sensor malfunction or the limited number of valid measurements. Further data collection and sensor validation would be necessary before drawing reliable conclusions.


### Detected Alerts

Three measurements exceed the established threshold:

- **S_NORTE:** 185 µg/m³ — Critical Alert.
- **S_CENTRO:** 68.5 µg/m³ — Moderate Alert.
- **S_CENTRO:** 74.2 µg/m³ — Moderate Alert.

These results highlight differences between sensors and identify measurements that require further investigation.


## 6. Tools & Technologies

- Python
- Google Colab
- GitHub

The project uses Python data structures, functions, conditional statements, loops, and basic statistical operations, without external library dependencies.


## 7. Project Structure

```text
DA_IoT_Sensor_Anomaly_Monitoring/
│
├── DA_Proyecto1(6).ipynb
└── README.md
```


## 8. Potential Improvements

- Integrate real environmental sensor datasets.
- Collect a larger volume of measurements to obtain more reliable and representative metrics.
- Analyze temporal trends using time series.
- Add comparative visualizations across sensors and locations.
- Investigate anomaly frequency and distribution.


## 9. Notebook

[Access the complete analysis on GitHub](https://github.com/delitricia/DA_Monitor-de-Anomal-as-en-Sensores-IoT-Calidad-del-Aire-/blob/main/DA_Proyecto1%286%29.ipynb)

---

**Data Analysis Project | Python | IoT | Air Quality**





---

# Español

# Monitor de Anomalías en Sensores IoT – Calidad del Aire

## 1. Descripción del proyecto

Proyecto de **Data Analysis** enfocado en la monitorización de la calidad del aire mediante datos de sensores IoT.

El objetivo es analizar mediciones de partículas finas (PM2.5), validar la calidad de los registros, calcular indicadores estadísticos e identificar posibles anomalías y niveles elevados de contaminación.

**Nota:** El proyecto utiliza datos sintéticos con fines demostrativos. No proceden de sensores reales ni representan mediciones ambientales de una ciudad.


## 2. Objetivos del análisis

- Validar y depurar las lecturas de los sensores.
- Identificar registros inválidos y posibles errores técnicos.
- Calcular la concentración media de PM2.5 por sensor.
- Detectar y clasificar alertas ambientales.
- Comparar los resultados entre distintas zonas.


## 3. Dataset

Dataset sintético compuesto por 12 registros de tres sensores:

| Sensor | Zona | Registros |
|---|---|---:|
| S_NORTE | Norte | 4 |
| S_SUR | Sur | 4 |
| S_CENTRO | Centro | 4 |

**Variables principales:**

- `sensor_id`: identificador del sensor.
- `hora`: hora de registro.
- `pm25`: concentración de partículas PM2.5 (µg/m³).


## 4. Metodología

El análisis sigue tres etapas principales:


### 4.1. Validación de datos

Se revisan las lecturas de los sensores para identificar valores ausentes o inválidos.

- Los valores nulos se excluyen.
- Los valores negativos se consideran inválidos.
- Solo las mediciones válidas se utilizan en los cálculos posteriores.

**Criterio de validación:**

$$
\text{Lectura válida} =
\begin{cases}
\text{Sí}, & PM2.5 \geq 0 \\
\text{No}, & PM2.5 < 0 \text{ o valor nulo}
\end{cases}
$$

Se desarrolló la función de Python `validacion_lecturas()` para automatizar el proceso de validación y separar las lecturas válidas de las inválidas.


### 4.2. Cálculo del promedio de PM2.5

Se calcula la concentración media de PM2.5 de cada sensor, sumando sus mediciones válidas y dividiendo el resultado entre el número de lecturas válidas.

**Cálculo:**

$$
\text{Promedio} =
\frac{\text{Suma de lecturas válidas}}
{\text{Número de lecturas válidas}}
$$

Esto permite comparar los niveles de contaminación entre las distintas zonas.

Se creó la función de Python `promedio_zona()` para automatizar el cálculo del promedio de cada sensor.


### 4.3. Detección de alertas ambientales

Las mediciones se comparan con los siguientes umbrales establecidos:

**Clasificación de alertas:**

$$
\text{Nivel de alerta} =
\begin{cases}
\text{Sin alerta}, & PM2.5 \leq 50 \\
\text{Moderada}, & 50 < PM2.5 \leq 75 \\
\text{Crítica}, & PM2.5 > 75
\end{cases}
$$

Se desarrolló la función de Python `alerta_ambiental()` para identificar automáticamente las mediciones que superan estos umbrales y clasificar las alertas correspondientes.

Esta clasificación permite detectar concentraciones elevadas de partículas contaminantes que pueden requerir una revisión más detallada.


## 5. Resultados

### Calidad de los datos

| Indicador | Resultado |
|---|---:|
| Registros totales | 12 |
| Registros válidos | 10 |
| Registros inválidos | 2 |
| Porcentaje inválido | 16,67 % |


### Promedio de PM2.5 por sensor

| Sensor | Promedio (µg/m³) |
|---|---:|
| S_NORTE | 66.62 |
| S_SUR | 19.75 |
| S_CENTRO | 58.17 |

**Observaciones:**

> **S_NORTE:** El promedio elevado está influenciado por una medición excepcionalmente alta (185 µg/m³), en comparación con las otras lecturas (28 y 21 µg/m³). Esto podría indicar un pico puntual de contaminación o un posible fallo del sensor.

> **S_SUR:** El promedio bajo podría indicar una calidad del aire relativamente buena. Sin embargo, también podría estar condicionado por un posible fallo del sensor o por el número limitado de mediciones válidas. Sería necesario recopilar más datos y verificar el funcionamiento del sensor antes de extraer conclusiones fiables.


### Alertas detectadas
Se identifican tres mediciones por encima del umbral establecido:

- **S_NORTE:** 185 µg/m³ — Alerta crítica.
- **S_CENTRO:** 68,5 µg/m³ — Alerta moderada.
- **S_CENTRO:** 74,2 µg/m³ — Alerta moderada.

Los resultados permiten identificar diferencias entre sensores y localizar mediciones que requieren una revisión más detallada.


## 6. Herramientas utilizadas

- Python
- Google Colab
- GitHub

Se emplean estructuras de datos, funciones, condicionales, bucles y operaciones estadísticas básicas, sin dependencias externas.


## 7. Estructura del proyecto

```text
DA_Monitor-de-Anomalias-en-Sensores-IoT/
│
├── DA_Proyecto1(6).ipynb
└── README.md
```

## 8. Posibles mejoras

- Incorporar datasets reales de sensores ambientales.
- Recopilar un mayor volumen de mediciones para obtener métricas más fiables y representativas.
- Analizar tendencias temporales mediante series de tiempo.
- Añadir visualizaciones comparativas entre sensores y zonas.
- Investigar la frecuencia y distribución de anomalías.

## 9. Notebook

[Consultar el análisis completo en GitHub](https://github.com/delitricia/DA_Monitor-de-Anomal-as-en-Sensores-IoT-Calidad-del-Aire-/blob/main/DA_Proyecto1%286%29.ipynb)

---

**Proyecto de Data Analysis | Python | IoT | Calidad del Aire**



