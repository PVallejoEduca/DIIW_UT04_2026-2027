# Diseño responsive

El diseño responsive hace que contenido y controles se adapten al espacio disponible, no a una lista cerrada de dispositivos.

## Base flexible

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Se combinan contenedores fluidos, imágenes flexibles, unidades adecuadas y layouts con Flexbox o Grid. Deben evitarse anchos fijos que provoquen desplazamiento horizontal.

## Mobile first

Se escribe primero el estilo base para espacios reducidos y se añaden mejoras cuando existe anchura suficiente:

```css
.tarjetas { display: grid; gap: 1rem; }

@media (min-width: 48rem) {
  .tarjetas { grid-template-columns: repeat(2, 1fr); }
}
```

Los puntos de ruptura deben surgir del contenido. No representan marcas de teléfono concretas.

## Consultas del entorno

Además del ancho, las media queries pueden responder a orientación, contraste, esquema de color, capacidad de puntero o preferencia de movimiento. Las container queries permiten adaptar un componente al tamaño de su contenedor.

Una interfaz responsive conserva jerarquía, legibilidad, objetivos táctiles suficientes y orden lógico en todos los tamaños.
