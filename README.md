# Predicción de suscripción a depósitos a plazo en campañas bancarias

Modelo de clasificación que estima la probabilidad de que un cliente contrate un depósito a plazo tras una campaña de telemarketing de un banco portugués (dataset *Bank Marketing*, UCI).

## Problema de negocio

Las campañas por llamada telefónica son costosas y la mayoría de clientes no acepta la oferta. Si se estima de antemano la probabilidad de suscripción de cada cliente, el banco puede priorizar a quién llamar, reducir costos y mejorar la tasa de conversión.

## Datos

Registros de campañas de marketing directo con información del cliente y de los contactos previos. Variable objetivo: `y_yes` (1 = suscribe, 0 = no suscribe).

## Método

**1. Exploración:** estadísticas descriptivas y matriz de correlación.

**2. Preparación:** separación en entrenamiento y prueba, y estandarización de variables (`StandardScaler`).

**3. Modelado:** regresión logística regularizada (C = 0.001), evaluada con curva ROC y AUC; y regresión logística con penalización L1 (`liblinear`) para seleccionar las variables más relevantes.

## Resultados

| Modelo | Métrica | Entrenamiento | Prueba |
|---|---|---|---|
| Regresión logística (C = 0.001) | AUC | 0.854 | 0.868 |
| Regresión logística L1 | Exactitud | 0.891 | 0.895 |

Con un AUC de prueba cercano a 0.87, el modelo ordena bien a los clientes según su probabilidad de suscribir y no muestra sobreajuste. Como solo una minoría de clientes suscribe, la exactitud por sí sola no es una buena medida; por eso el AUC es el indicador principal.

## Aplicación

Ordenar la base de clientes por probabilidad predicha y concentrar las llamadas en los segmentos de mayor puntaje, eligiendo el umbral según el costo de cada llamada y el valor de cada depósito captado.

## Herramientas

Python · pandas · scikit-learn · matplotlib · seaborn. Notebook: `curvas_ROC_VM.ipynb` (se puede abrir en Google Colab).
