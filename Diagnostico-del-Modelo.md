# Diagnóstico del modelo

## Normalidad

### Test de Shapiro-Wilk

```math
W=
\frac{
\left(
\sum_{i=1}^{n}a_ie_{(i)}
\right)^2
}
{
\sum_{i=1}^{n}
(e_i-\overline e)^2
}
```

### Test de Jarque-Bera

```math
JB=
\frac{n}{6}
\left(
S^2+\frac{(K-3)^2}{4}
\right)
```

## Homocedasticidad

### Breusch-Pagan

Detecta heterocedasticidad en los residuos.

## Autocorrelación

### Durbin-Watson

```math
DW=
\frac{
\sum_{t=2}^{n}
(e_t-e_{t-1})^2
}
{
\sum_{t=1}^{n}
e_t^2
}
```

## Multicolinealidad

### VIF

```math
VIF_j=
\frac{1}{1-R_j^2}
```

Interpretación:

- VIF < 5 → aceptable
- 5 ≤ VIF < 10 → precaución
- VIF ≥ 10 → problema importante