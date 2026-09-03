# Flexbox

Flexbox es un modelo de distribución **unidimensional**: organiza elementos principalmente en una fila o una columna.

```css
.barra {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}
```

## Dos ejes

El eje principal depende de `flex-direction`; el transversal es perpendicular. `justify-content` distribuye sobre el eje principal y `align-items` sobre el transversal.

## Tamaño de los elementos

- `flex-grow` reparte espacio libre.
- `flex-shrink` determina cuánto puede reducirse un elemento.
- `flex-basis` fija su tamaño base.
- `flex` agrupa las tres propiedades.

`gap` expresa separación entre elementos sin añadir márgenes externos. `flex-wrap` permite crear nuevas líneas cuando falta espacio.

## Elección del modelo

Flexbox funciona bien para barras, grupos de acciones, navegación y alineaciones internas. Si filas y columnas deben coordinarse simultáneamente, Grid suele expresar mejor la intención.

Cambiar el orden visual con `order` no cambia el DOM ni la secuencia de teclado; un orden diferente puede crear una experiencia inaccesible.
