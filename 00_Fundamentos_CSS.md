# Fundamentos de CSS

CSS describe la presentación de un documento: color, tipografía, espacio, distribución y adaptación a distintos medios. Mantener el contenido en HTML y la presentación en CSS mejora la reutilización y el mantenimiento.

## Regla y cascada

```css
.aviso {
  color: #7a1f1f;
  padding: 1rem;
}
```

Una declaración ganadora depende del origen y la importancia, la capa de cascada, la especificidad y el orden de aparición. Conviene mantener selectores sencillos y evitar `!important` como mecanismo habitual.

## Herencia y valores

Propiedades como `color` suelen heredarse; otras como `margin` no. Los valores relativos (`rem`, `%`, `vw`) permiten adaptación, pero deben elegirse según la magnitud. `rem` resulta útil para tamaños vinculados a la configuración tipográfica del usuario.

## Modelo de caja

Cada elemento genera una caja compuesta por contenido, `padding`, borde y margen. Con:

```css
*, *::before, *::after { box-sizing: border-box; }
```

el ancho declarado incluye `padding` y borde, lo que facilita predecir el tamaño final.

## Propiedades personalizadas

```css
:root {
  --color-acento: #2457c5;
  --espacio-m: 1rem;
}
```

Las variables CSS ayudan a centralizar decisiones y crear un sistema coherente de color, espacio, tipografía y elevación.
