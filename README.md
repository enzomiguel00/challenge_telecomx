# 📊 Telecom X – Análisis de Churn de Clientes

## 📌 Descripción del proyecto

Telecom X es una empresa de telecomunicaciones que enfrenta un alto índice de evasión de clientes (Churn).  
En este proyecto se realiza un proceso completo de ETL (Extract, Transform, Load) y un análisis exploratorio de datos (EDA) con el objetivo de:

- Comprender el comportamiento de los clientes.
- Identificar patrones asociados al churn.
- Entregar un dataset limpio y estructurado al equipo de Ciencia de Datos para futuros modelos predictivos.

Este proyecto forma parte del Challenge Telecom X – Programa ONE (Alura).

---

## 🎯 Objetivo del análisis

- Extraer datos desde una API (simulada mediante un archivo JSON).
- Limpiar y transformar datos anidados.
- Realizar análisis exploratorio con Pandas y Matplotlib.
- Obtener insights que expliquen la evasión de clientes.
- Preparar los datos para modelos de Machine Learning.

---

## 🛠️ Tecnologías utilizadas

- **Python 3**
- **Pandas**
- **Matplotlib**
- **Google Colab**
- **Google Drive**

Cursos aplicados:
- Pandas: conociendo la biblioteca
- Pandas E/S: trabajando con diferentes formatos de archivo
- Pandas: transformación y manipulación de datos
- Visualización de datos con bibliotecas de Python

---

## 🔄 Proceso ETL

### 1️⃣ Extracción
- Conexión a Google Drive.
- Lectura de datos en formato JSON.
- Conversión inicial a DataFrame.

### 2️⃣ Transformación
- Normalización de datos anidados (`json_normalize`).
- Limpieza de valores nulos.
- Conversión de variables categóricas y numéricas.
- Eliminación de duplicados.
- Preparación del dataset para análisis y modelado.

### 3️⃣ Carga y análisis
- Análisis exploratorio (EDA).
- Visualización de churn según:
  - Tipo de contrato
  - Antigüedad del cliente (tenure)
  - Distribución general de evasión

---

## 📈 Ejemplos de gráficos generados

- **Distribución de Churn**  
  Permite observar la proporción de clientes que abandonan el servicio.

- **Churn por tipo de contrato**  
  Evidencia que los contratos mensuales presentan mayor tasa de evasión.

- **Tenure vs Churn**  
  Muestra que los clientes con menor antigüedad son más propensos a abandonar.

---

## 🔍 Principales insights obtenidos

- El churn es significativamente mayor en clientes con contratos de corto plazo.
- Los clientes nuevos (bajo tenure) tienen mayor probabilidad de evasión.
- La fidelización temprana es un factor clave para reducir el churn.
- El dataset ya se encuentra listo para aplicar modelos predictivos.

---

## ▶️ Instrucciones para ejecutar el notebook

1. Abrir **Google Colab**.
2. Montar Google Drive cuando se solicite.
3. Verificar que el archivo `TelecomX_Data.json`
4. Ejecutar las celdas en orden:
- Extracción
- Transformación
- Carga y análisis
- Informe Final

---

## Autor

**Miguel Vasquez**  
Proyecto realizado como parte del **Programa ONE – Alura**

