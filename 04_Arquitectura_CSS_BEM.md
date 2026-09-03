# Arquitectura CSS y BEM

Cuando una hoja de estilos crece, el principal problema deja de ser escribir propiedades y pasa a ser controlar dependencias. Una arquitectura CSS busca reglas predecibles, reutilizables y fáciles de eliminar.

## BEM

BEM nombra clases mediante tres conceptos:

- **Bloque:** componente autónomo, por ejemplo `.card`.
- **Elemento:** parte del bloque, `.card__title`.
- **Modificador:** variante o estado, `.card--featured`.

```html
<article class="card card--featured">
  <h2 class="card__title">...</h2>
</article>
```

BEM no exige que el DOM reproduzca el nombre ni que todos los elementos tengan modificadores. Su valor está en declarar relaciones sin selectores profundamente anidados.

## Otras estrategias

OOCSS separa estructura y apariencia; SMACSS organiza reglas por categorías; los sistemas de utilidades combinan clases pequeñas. Ninguna metodología elimina la necesidad de documentar componentes, estados y tokens.

## Reglas prácticas

- Mantener baja la especificidad.
- Separar estilos globales, composición, componentes y utilidades.
- Evitar seleccionar por una estructura HTML frágil.
- Definir estados con nombres explícitos.
- Eliminar código muerto y comprobar regresiones visuales.

Lectura del material: [OOCSS, BEM y SMACSS](https://picodotdev.github.io/blog-bitix/2021/01/las-metodologias-oocss-bem-y-smacss-para-organizar-los-estilos-css/).
