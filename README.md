# IoT Sensor Anomaly Monitoring – Air Quality Analysis

[English](#english) | [Español](#español)

---

# English

# IoT Sensor Anomaly Monitoring – Air Quality Analysis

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

Synthetic dataset consisting of 12 records from three sensors:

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

The analysis is structured into three main stages:

```mermaid
flowchart TD
    A["IoT Sensor Data"] --> B["Data Validation and Cleaning"]
    B --> C["Statistical Analysis"]
    C --> D["Average Calculation"]
    C --> E["Alert Detection"]
    D --> F["Results Interpretation"]
    E --> F
```

### 4.1. Data Validation

Null and negative readings are excluded from the analysis.

$$
PM_{2.5} \geq 0
$$

### 4.2. Statistical Analysis

The average of valid readings is calculated for each sensor:

$$
\overline{PM}_{2.5} =
\frac{\sum_{i=1}^{n} PM_{2.5,i}}{n}
$$

### 4.3. Alert Classification

An operational threshold of 50 µg/m³ is established:

| Condition | Classification |
|---|---|
| PM2.5 ≤ 50 | No Alert |
| 50 < PM2.5 ≤ 75 | Moderate Alert |
| PM2.5 > 75 | Critical Alert |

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

El análisis se estructura en tres etapas:

```mermaid
flowchart TD
    A["Datos de sensores IoT"] --> B["Validación y limpieza"]
    B --> C["Análisis estadístico"]
    C --> D["Cálculo de promedios"]
    C --> E["Detección de alertas"]
    D --> F["Interpretación de resultados"]
    E --> F
```

### 4.1. Validación de datos

Se excluyen los registros nulos y negativos.

$$
PM_{2.5} \geq 0
$$

### 4.2. Análisis estadístico

Se calcula el promedio de las lecturas válidas por sensor:

$$
\overline{PM}_{2.5} =
\frac{\sum_{i=1}^{n} PM_{2.5,i}}{n}
$$

### 4.3. Clasificación de alertas

Se establece un umbral operativo de 50 µg/m³:

| Condición | Clasificación |
|---|---|
| PM2.5 ≤ 50 | Sin alerta |
| 50 < PM2.5 ≤ 75 | Moderada |
| PM2.5 > 75 | Crítica |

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
| S_NORTE | 66,62 |
| S_SUR | 19,75 |
| S_CENTRO | 58,17 |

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

- Incorporar datos reales de sensores ambientales.
- Analizar tendencias temporales mediante series de tiempo.
- Añadir visualizaciones comparativas por sensor y zona.
- Estudiar la frecuencia y distribución de anomalías.

## 9. Notebook

[Consultar el análisis completo en GitHub](https://github.com/delitricia/DA_Monitor-de-Anomal-as-en-Sensores-IoT-Calidad-del-Aire-/blob/main/DA_Proyecto1%286%29.ipynb)

---

**Proyecto de Data Analysis | Python | IoT | Calidad del Aire**



