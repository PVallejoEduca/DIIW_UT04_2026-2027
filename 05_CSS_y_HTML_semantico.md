# CSS y HTML semántico

CSS puede cambiar la apariencia, pero no debería ocultar la estructura del documento. Primero se elige el elemento HTML por su significado y comportamiento; después se presenta con CSS.

## Separación de responsabilidades

- HTML define encabezados, regiones, listas, formularios y relaciones.
- CSS define jerarquía visual, distribución y adaptación.
- JavaScript añade comportamiento cuando es necesario.

Un `<h2>` no se elige por su tamaño y un `<button>` no se sustituye por un `<div>` para facilitar el estilo.

## Estados de interacción

Los componentes deben cubrir `:hover`, `:focus-visible`, `:active`, `:disabled`, validación y estados de carga. El foco debe ser visible y no depender solo del color.

```css
.button:focus-visible {
  outline: 3px solid currentColor;
  outline-offset: 3px;
}
```

## Ocultar contenido

`display: none` y `visibility: hidden` suelen retirar contenido del árbol de accesibilidad. Para texto destinado solo a lectores de pantalla se utiliza una técnica de ocultación visual específica, comprobada en distintos navegadores. No se debe ocultar información esencial únicamente en estados de puntero.

La presentación debe resistir zoom, aumento de texto, alto contraste, ausencia de imágenes y pérdida parcial de CSS sin destruir el significado básico.
