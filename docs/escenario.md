## Escenario - Sobrecalentamiento y condiciones fuera de rango

El sistema procesa señales provenientes de sensores de temperatura, presión y humedad.
La data se analiza de forma continua mediante reglas configurables y un modelo de ML (Isolation Forest).

## Señales procesadas

- Temperatura
- Presión
- Humedad

## Reglas actuales

| Regla | Condición | Duración | Severidad |
|---|---|---:|---|
| Over heat | Temperatura >= 89 °C | 1 s | Critic |
| Over pressure | Presión >= 90 | 1 s | Critic |
| Low humidity | Humedad < 60 % | 1 s | Critic |
| ML temp anomaly | El modelo marca la temperatura como anomalía (`-1`) | 1 s | Critic |

## Comportamiento

IF temperatura >= 89 °C
FOR 1 segundo
THEN genera evento critico

## Análisis

Dashboard en localhost (Streamlit) conectado a la API (FastAPI) para visualizar métricas y eventos en tiempo real.
