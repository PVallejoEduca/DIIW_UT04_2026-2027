# CSS Grid

CSS Grid es un sistema **bidimensional** que controla filas y columnas. Permite describir la estructura del layout sin introducir elementos HTML puramente decorativos.

```css
.galeria {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1.25rem;
}
```

## Conceptos

- **Contenedor grid:** elemento con `display: grid`.
- **Pistas:** filas y columnas.
- **Líneas:** límites numerados entre pistas.
- **Celda y área:** espacio donde se colocan los elementos.
- **Grid explícita e implícita:** pistas declaradas y pistas creadas automáticamente.

La unidad `fr` reparte el espacio disponible. `minmax()` establece límites y `repeat()` evita repeticiones. `auto-fit` y `auto-fill` ayudan a construir cuadrículas fluidas.

## Áreas con nombre

```css
.pagina {
  display: grid;
  grid-template-areas: "cabecera" "contenido" "pie";
}
```

Las áreas pueden hacer legible un layout, pero el orden del HTML debe seguir teniendo sentido sin CSS. Grid modifica la colocación visual, no el orden accesible.

Referencia complementaria: [Jen Simmons — Layout Land](https://labs.jensimmons.com/).
