# VELTRA Motors — Landing con showroom 3D

Prototipo de landing page para venta de vehículos con un showroom 3D interactivo construido con **three.js**.

## Qué incluye

- Hero 3D con un concept car real (GLB), HDRI de estudio, sombras y rotación por arrastre (mouse, touch y flechas del teclado).
- Configurador de pintura en tiempo real (4 colores).
- Secciones de gama, experiencia, financiación, testimonio y reserva con formulario validado.
- Responsive (1440 / 768 / 390), accesible (WCAG AA, foco visible, `prefers-reduced-motion`).
- Tipografía self-hosted (Inter + Space Grotesk, variable woff2, subset latino).

## Stack

HTML + CSS + JavaScript vanilla, three.js vía import map. Sin build step.

## Cómo ejecutarlo

Los assets 3D se cargan por `fetch`, así que hace falta un servidor local:

```bash
python3 -m http.server 8765
```

Abre <http://localhost:8765>.

## Estructura

```
index.html          # página completa (estilos, escena 3D y UI)
SPEC.md             # contrato de diseño: tokens, secciones, movimiento
assets/
  CarConcept.glb   # vehículo 3D
  studio_small_03_1k.hdr
fonts/
  inter-var.woff2
  space-grotesk-var.woff2
```

## Créditos y licencias

- **Car Concept** por [Khronos Group](https://github.com/KhronosGroup/glTF-Sample-Assets), basado en un modelo CC0 de Unity Fan. Licencia [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **studio_small_03 HDRI** por [Poly Haven](https://polyhaven.com). Licencia CC0.
- **three.js** por mrdoob y contribuidores. Licencia MIT.
- **Inter** y **Space Grotesk** por sus autores. Licencia SIL Open Font License 1.1.

Marca y contenido de VELTRA son ficticios, creados para esta demostración.
