# Radar de empleo tech

Web pública que muestra qué tecnologías piden las empresas en España y cómo evoluciona la demanda. Incluye una bitácora de su propia construcción. Es un proyecto de portafolio: importa tanto el proceso (issues, ramas, PR, tests, despliegue) como el resultado.

## Estado

Fase 0, cimientos. Todavía no hay código en `backend/`, `frontend/` ni `infra/`. Actualiza esta sección al cerrar cada fase.

## Stack

- API: ASP.NET Core en .NET 10, EF Core, SQL Server (LocalDB en local, Azure SQL en producción)
- Front: React, TypeScript, Vite
- Tests: xUnit, Vitest, Playwright
- CI/CD: GitHub Actions. Nube: Azure, con Bicep

El porqué está en `docs/decisiones/`.

## Estructura

- `backend/src/Radar.Api`: un solo proyecto, con carpetas por funcionalidad
- `backend/tests`: tests de la API
- `frontend/`: aplicación React
- `infra/`: Bicep
- `docs/decisiones/`: decisiones de arquitectura (ADR)
- `docs/bitacora/`: diario público, que la web muestra
- `docs/mercado/`: datos de demanda y sus fuentes

## Comandos

Aún no hay. Añade aquí cada comando de compilar, probar o formatear en la misma PR que lo haga funcionar.

## Convenciones

- Código, nombres y rutas de la API en inglés. Documentación, issues, PR y textos de la web en español.
- Commits con prefijo: `feat:`, `fix:`, `test:`, `docs:`, `refactor:`, `ci:`, `chore:`.
- La solución más simple que cumpla el issue. Nada de capas, interfaces o dependencias "por si acaso".
- Una dependencia nueva se justifica en la PR.

## Flujo de trabajo

1. Todo cambio parte de un issue con criterios de aceptación.
2. Rama desde `main` actualizado: `tipo/numero-descripcion`, por ejemplo `feat/12-ranking-tecnologias`.
3. PR pequeña que enlaza el issue. Nunca se hace push directo a `main`.
4. CI en verde y squash merge. Las ramas fusionadas no se borran, y tampoco se reutilizan: el siguiente cambio sale de `main`.

## Terminado significa

- Se cumplen los criterios del issue.
- El comportamiento nuevo tiene tests, y pasan todos.
- Se ha probado de verdad (petición a la API o navegador), no solo compilado.
- La documentación afectada está al día.

## Límites

- El repositorio es privado por ahora, pero será público con todo su historial: ningún secreto, correo personal ni cadena de conexión real.
- No hacer scraping de LinkedIn. Los datos se introducen a mano, con fecha, fuente y enlace.
- Una cifra como "3000+" es un mínimo y se marca como tal. No inventar ni estimar datos.
- No crear recursos de Azure con coste sin aprobación expresa.
- El equipo local tiene 8 GB de RAM y no usa Docker. Nada del día a día puede depender de él.
