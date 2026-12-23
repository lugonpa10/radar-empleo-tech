---
paths:
  - "frontend/**/*.{ts,tsx,css}"
---

# Frontend

- TypeScript estricto, sin `any`.
- Los datos del servidor van con TanStack Query. No los copies a estado local.
- Los tipos de la API se generan desde OpenAPI. No los escribas a mano.
- Toda vista con datos resuelve cuatro estados: carga, error, vacío y contenido. La primera carga puede ser lenta porque la API y la base de datos se duermen.
- HTML semántico, navegación con teclado y contraste suficiente.
- En los tests, busca por rol o texto visible, no por clase CSS.
