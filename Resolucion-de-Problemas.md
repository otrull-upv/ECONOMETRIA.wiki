# Resolución de Problemas

Esta sección recoge los problemas más habituales y cómo solucionarlos.

---

## La aplicación no se inicia

### Posibles causas

- El servidor no está disponible.
- Problemas de red.
- Navegador incompatible.

### Soluciones

1. Recargar la página.
2. Probar otro navegador.
3. Comprobar la conexión a Internet.
4. Reiniciar la sesión.

---

## No aparecen variables para seleccionar

### Posibles causas

- Archivo incorrecto.
- Error de importación.
- Datos vacíos.

### Soluciones

1. Verificar la carga del fichero.
2. Revisar el formato CSV.
3. Comprobar que existan columnas válidas.

---

## Error al ajustar el modelo

### Posibles causas

- Valores perdidos.
- Variables constantes.
- Muestra insuficiente.

### Soluciones

1. Eliminar registros incompletos.
2. Revisar las variables seleccionadas.
3. Aumentar el tamaño de la muestra.

---

## Multicolinealidad elevada

### Síntomas

- Coeficientes inestables.
- Grandes errores estándar.
- VIF elevados.

### Soluciones

- Eliminar variables redundantes.
- Utilizar Ridge.
- Utilizar Lasso.
- Aplicar Elastic Net.

---

## El modelo presenta heterocedasticidad

### Síntomas

- Breusch-Pagan significativo.
- Residuos con dispersión creciente.

### Soluciones

- Transformar variables.
- Añadir variables explicativas relevantes.
- Utilizar errores estándar robustos.

---

## Autocorrelación en los residuos

### Síntomas

- Durbin-Watson alejado de 2.
- Breusch-Godfrey significativo.

### Soluciones

- Utilizar Cochrane-Orcutt.
- Incorporar retardos.
- Emplear modelos temporales.

---

## El modelo ARIMA no converge

### Posibles causas

- Serie demasiado corta.
- Sobreparametrización.
- Datos con anomalías.

### Soluciones

1. Reducir órdenes del modelo.
2. Aplicar diferenciación.
3. Eliminar valores atípicos extremos.

---

## Las predicciones parecen incorrectas

### Posibles causas

- Mala especificación del modelo.
- Datos anómalos.
- Horizonte excesivamente largo.

### Soluciones

- Comparar varios modelos.
- Revisar los residuos.
- Validar mediante Train/Test.

---

## Gráficos vacíos

### Posibles causas

- Datos incompletos.
- Variables incompatibles.

### Soluciones

1. Recargar los datos.
2. Seleccionar variables válidas.
3. Reejecutar el análisis.

---

## Rendimiento lento

### Posibles causas

- Ficheros muy grandes.
- Modelos complejos.
- Muchas variables explicativas.

### Soluciones

- Reducir dimensionalidad.
- Aplicar selección de variables.
- Utilizar una muestra inicial para exploración.

---

# Antes de solicitar ayuda

Revise los siguientes aspectos:

- ¿Los datos se cargaron correctamente?
- ¿Existen valores perdidos?
- ¿La variable respuesta es adecuada para el modelo seleccionado?
- ¿Se han revisado los diagnósticos?
- ¿Existen problemas de multicolinealidad?

La mayoría de incidencias suelen estar relacionadas con los datos de entrada o con una especificación inadecuada del modelo.