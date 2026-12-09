# Presentaciones editables (PowerPoint / Google Slides)

Úsalo cuando el usuario elige **editable**. El resultado se puede abrir y cambiar en PowerPoint o Google Slides, pero no lleva las animaciones del HTML.

- **PowerPoint (.pptx):** carga la skill `pptx` y construye ahí. Si quieren llevarlo a Google Slides, el .pptx se sube a Drive y se abre con Slides.
- **Google Slides directo:** solo si el conector de Google Slides/Drive está conectado; carga la skill `google-workspace` antes de crear el archivo. Si no está conectado, entrega el .pptx y dilo en una línea.
- **Praxis:** para un account review o una propuesta técnica/comercial, usa las plantillas `.pptx` de `praxis/templates/editables/` (guía: `praxis/references/plantillas-editables.md`) en lugar de armar desde cero.
- Estructura y textos: usa la misma historia de la plantilla animada de la marca (mismo orden de diapositivas) para que ambas versiones digan lo mismo.

## Identidad por marca (16:9)

| | Global Transactions / Karpay | fluXOne | Praxis |
|---|---|---|---|
| Fondo | papel `#f8f9fb`; oscuro `#241542` | blanco `#ffffff` o negro `#000000` | blanco; banda navy `#1a2347` |
| Color principal | morado `#5c2d91` | cian `#1e9fd6` | naranja `#e96326` |
| Acento | teal `#3dbfa0` (solo estados positivos) | pilares: Cobrar `#3cb8eb` · Conciliar `#ab4b96` · Pagar `#f5b5d2` · Decidir `#4e154f` | azul `#2f3e87` |
| Tinta | `#1c1626` | `#000000` / `#ffffff` | `#1a2347` |
| Tipografía | Helvetica Neue / Arial | Plus Jakarta Sans (peso máx. 600) | Inter |
| Logos | `assets/logos/global-transactions-*.png`, `karpay-*.svg`, `praxis-endoso.png` (3 logos en portada) | `assets/logos/fluxone-negro.png` / `-blanco.png`; "by Praxis" | `assets/logos/praxis-color.png` / `-blanco.png`; gráficos en `assets/graficos/` (arcos, ciudad) |
| No hacer | rosados ni lilas | etiquetas "una empresa de…" | copiar diapositivas como documento |

Logos SVG: conviértelos a PNG antes de insertarlos si la herramienta no acepta SVG. Títulos ≤ 2 líneas, cuerpo ≥ 18 pt, un mensaje por diapositiva.
