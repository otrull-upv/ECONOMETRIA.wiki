# Predicción

La aplicación permite generar predicciones a partir de modelos de regresión y series temporales.

## Predicción en modelos de regresión

### Objetivo

Estimar el valor esperado de la variable respuesta para nuevos valores de las variables explicativas.

## Procedimiento

### Paso 1

Ajuste un modelo de regresión.

Puede utilizar:

- Regresión lineal.
- Ridge.
- Lasso.
- Elastic Net.
- Regresión logística.

### Paso 2

Acceda a la pestaña **Predicción**.

### Paso 3

Introduzca los nuevos valores de las variables explicativas.

Ejemplo:

| Variable | Valor |
|-----------|--------|
| Edad | 35 |
| Ingresos | 2500 |
| Experiencia | 10 |

### Paso 4

Pulse **Generar predicción**.

## Resultados

La aplicación mostrará:

- Valor predicho.
- Intervalo de confianza (si está disponible).
- Error estándar de la predicción.

## Interpretación

Una predicción representa la respuesta esperada para el conjunto de características especificado.

---

## Predicción en regresión logística

Cuando se utiliza regresión logística, la aplicación proporciona:

- Probabilidad estimada.
- Clase predicha.
- Tabla de clasificación.

### Ejemplo

```text
Probabilidad de compra = 0.82

Clasificación = Compra
```

---

# Predicción en series temporales

Los modelos temporales permiten realizar previsiones futuras.

## Modelos compatibles

- ETS
- ARIMA
- ARIMAX

## Procedimiento

### Paso 1

Seleccione la serie temporal.

### Paso 2

Ajuste el modelo.

### Paso 3

Indique el horizonte de predicción.

Ejemplos:

- 6 meses
- 12 meses
- 24 meses

### Paso 4

Pulse **Generar previsión**.

---

## Resultados

La aplicación genera:

- Valores previstos.
- Intervalos de confianza.
- Representación gráfica.

## Interpretación de intervalos

### Intervalo estrecho

Indica menor incertidumbre.

### Intervalo amplio

Indica mayor incertidumbre.

---

## Comparación de modelos

Se recomienda comparar varios modelos utilizando:

- MAE
- RMSE
- MAPE
- AIC
- BIC

El modelo con menor error suele proporcionar mejores previsiones.

---

## Buenas prácticas

### Regresión

- Evite extrapolar fuera del rango de los datos observados.
- Revise previamente los diagnósticos del modelo.

### Series temporales

- Compruebe que los residuos sean ruido blanco.
- Revise la estacionariedad.
- Valide las previsiones mediante conjuntos Train/Test.