# Modelos de regresión

## Regresión lineal

Permite estudiar relaciones lineales entre variables.

### Modelo

```math
Y=\beta_0+\beta_1X_1+\cdots+\beta_kX_k+\varepsilon
```

## Regresión logística

Utilizada cuando la variable respuesta es binaria.

Ejemplos:

- Aprobado / suspenso.
- Compra / no compra.
- Defecto / no defecto.

## Ridge

Añade una penalización L2 para reducir el problema de sobreajuste.

Especialmente útil cuando existe multicolinealidad.

## Lasso

Añade una penalización L1.

Puede eliminar automáticamente variables poco relevantes.

## Elastic Net

Combina las ventajas de Ridge y Lasso.

## Selección del modelo

Como regla general:

- Lineal → variable respuesta continua.
- Logística → variable respuesta binaria.
- Ridge → alta multicolinealidad.
- Lasso → selección automática.
- Elastic Net → situaciones intermedias.