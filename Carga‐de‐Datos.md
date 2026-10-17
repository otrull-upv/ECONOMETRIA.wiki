# Carga de datos

## Formatos admitidos

- CSV
- Datos de ejemplo incluidos en la aplicación

## Recomendaciones

### Datos de regresión

Las columnas deben representar variables.

Ejemplo:

| edad | ingresos | gasto |
|-------|----------|--------|
| 23 | 1200 | 800 |
| 45 | 3000 | 1400 |

### Series temporales

Se recomienda incluir:

- Columna de fecha.
- Columna con valores observados.

Ejemplo:

| fecha | demanda |
|---------|-----------|
| 2024-01 | 1050 |
| 2024-02 | 1120 |

## Valores perdidos

Antes del análisis es recomendable revisar:

- Valores vacíos.
- Errores de formato.
- Variables duplicadas.
``