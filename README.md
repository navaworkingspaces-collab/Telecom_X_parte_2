# 📡 Telecom X — Parte 2: Predicción de Cancelación (Churn)

## 📌 Descripción

Este proyecto forma parte del desafío de Data Science de Telecom X. El objetivo es desarrollar modelos predictivos capaces de identificar qué clientes tienen mayor probabilidad de cancelar sus servicios, permitiendo a la empresa anticiparse al problema y aplicar estrategias de retención.

## 🎯 Objetivos

- Preparar los datos para el modelado (tratamiento, codificación, normalización)
- Realizar análisis de correlación y selección de variables
- Entrenar y comparar modelos de clasificación
- Evaluar el rendimiento con métricas clave
- Interpretar resultados e identificar los factores más influyentes en la cancelación
- Proponer estrategias de retención basadas en los hallazgos

## 🗂️ Estructura del proyecto

```
Telecom_X_parte_2/
│
├── Telecom_X_parte_2.ipynb   # Notebook principal con todo el pipeline
├── TelecomX_tratado.csv      # Dataset limpio proveniente de la Parte 1
└── README.md                 # Documentación del proyecto
```

## 🔧 Pipeline del proyecto

1. **Extracción** — Carga del CSV tratado en la Parte 1
2. **Preparación de datos**
   - Eliminación de columnas irrelevantes (`customerid`)
   - Encoding de variables categóricas (Label Encoding y One-Hot Encoding)
   - Verificación de proporción de churn
   - Normalización con StandardScaler
   - Imputación de valores nulos
3. **Correlación y selección de variables**
   - Matriz de correlación
   - Análisis dirigido: tiempo de contrato y gasto total vs cancelación
4. **Modelado predictivo**
   - División de datos 80/20 con estratificación
   - Entrenamiento de Regresión Logística y Random Forest
5. **Evaluación de modelos**
   - Métricas: Exactitud, Precisión, Recall, F1-score
   - Matrices de confusión
6. **Interpretación y conclusiones**
   - Importancia de variables por modelo
   - Informe final con estrategias de retención

## 📊 Resultados

| Métrica    | Regresión Logística | Random Forest |
|------------|---------------------|---------------|
| Exactitud  | 0.7395              | 0.7857        |
| Precisión  | 0.5060              | 0.6353        |
| Recall     | 0.7834              | 0.4519        |
| F1-score   | 0.6149              | 0.5281        |

La **Regresión Logística** fue el modelo más útil para este problema, detectando el 78% de los clientes en riesgo de cancelar.

## 🔑 Factores principales de cancelación

- **Antigüedad del cliente** — el predictor más fuerte: el churn ocurre principalmente en los primeros meses
- **Tipo de contrato** — contratos mes a mes tienen 42.7% de churn vs 2.8% en contratos de dos años
- **Tipo de internet** — usuarios de fibra óptica presentan el mayor riesgo de abandono
- **Método de pago** — el cheque electrónico está fuertemente asociado al churn
- **Servicios adicionales** — clientes con soporte técnico y seguridad en línea son más fieles

## 🛠️ Tecnologías utilizadas

- Python 3
- Pandas
- Scikit-learn
- Seaborn / Matplotlib
- Google Colab

## 📁 Datos

Los datos provienen del dataset público de Telecom X disponible en:
https://github.com/ingridcristh/challenge2-data-science-LATAM/blob/main/TelecomX_Data.json
