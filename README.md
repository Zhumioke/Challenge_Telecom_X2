Challenge Telecom X – Predicción de Cancelación de Clientes
🎯 Misión

Predecir qué clientes tienen mayor probabilidad de cancelar sus servicios para anticiparse y aplicar estrategias de retención.

🧠 Objetivos

Preparar los datos para modelado (limpieza, codificación y normalización).

Seleccionar variables relevantes.

Entrenar y evaluar modelos predictivos (Regresión Logística y Random Forest).

Interpretar resultados e identificar factores clave de cancelación.

🛠️ Herramientas

Python 3.11

Pandas, NumPy

Scikit-Learn

Matplotlib, Seaborn

📊 Proceso

Preparación de datos:

Eliminación de columnas irrelevantes.

Transformación de variables categóricas a numéricas (One-Hot Encoding).

Imputación de valores faltantes y normalización para modelos sensibles a escala.

Exploración y análisis:

Matriz de correlación.

Análisis dirigido: Tenure vs Churn, Cargo_Total vs Churn.

Modelado:

Regresión Logística (requiere normalización).

Random Forest (no requiere normalización).

Evaluación:

Métricas: Accuracy, Precision, Recall, F1-score.

Matriz de confusión.

Importancia de variables:

Regresión Logística: coeficientes de las variables.

Random Forest: importancia basada en la reducción de impureza.

📌 Resultados Clave

Clientes con menor tiempo de contrato y mayores cargos diarios o totales tienen más probabilidad de cancelar.

Variables más influyentes: tenure, Cargo_Total, Cuentas_Diarias, Cargo_Mensual.

La clase minoritaria (clientes que cancelan) presenta menor F1-score debido al desbalance de clases.

💡 Estrategias Recomendadas

Retener clientes nuevos mediante ofertas o comunicación personalizada.

Atender clientes con gastos elevados para reducir riesgo de cancelación.

Monitorizar indicadores de fidelidad, como tiempo de contrato y patrones de consumo.

PD: Pagina del Github,no permitio visuallizar los commits. Aun que en lista de proyecto si se ven.