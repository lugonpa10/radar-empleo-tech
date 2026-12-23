# Datos de mercado

Cada CSV recoge los recuentos de ofertas consultados en un mes. `2026-12.csv` es la investigación inicial y servirá como primeros datos de la base de datos.

| Columna | Significado |
|---|---|
| `fecha` | Día o mes al que corresponde el dato |
| `ambito` | Zona que cubre la fuente |
| `termino` | Tecnología o búsqueda, tal como aparece en la fuente |
| `es_minimo` | `true` si la fuente muestra algo como "3000+" |

## Cómo leerlos

- **No compares fuentes entre sí.** Cada una cuenta de forma distinta. Lo útil es ver cómo cambia una misma fuente con el tiempo.
- Una oferta puede mencionar varias tecnologías, así que las cifras no se suman.
- Las búsquedas de LinkedIn son amplias: "React" incluye ofertas que no son de React.
- Las cifras de Tecnoempleo son las del texto de sus artículos. Su gráfico, que puede incluir más tecnologías, no está recogido.
- findjobs.dev es un índice global, no de España.

## Cómo añadir datos

A mano, consultando la página pública y anotando fecha y enlace. No se hace scraping de LinkedIn.

Excepción: las cifras de `2026-12.csv` se leyeron con Claude Code, que abrió una vez cada página pública. Las de LinkedIn conviene comprobarlas a mano antes de publicarlas en la web.
