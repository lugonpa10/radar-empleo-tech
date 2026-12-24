# Radar de empleo tech

Web pública que muestra qué tecnologías piden las empresas en España y cómo evoluciona la demanda. Incluye una bitácora de su propia construcción. Es un proyecto de portafolio: importa tanto el proceso (issues, ramas, PR, tests, despliegue) como el resultado.

## Estado

Fase 1, API e integración continua. `backend/` tiene una API mínima y la CI la comprueba en cada PR (`.github/workflows/ci.yml`); todavía no hay código en `frontend/` ni `infra/`. Actualiza esta sección al cerrar cada fase.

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

Desde la raíz del repositorio:

```sh
dotnet run --project backend/src/Radar.Api               # arranca en http://localhost:5053
dotnet build backend/Radar.slnx                          # compila
dotnet test backend/Radar.slnx                           # prueba
dotnet format backend/Radar.slnx                         # formatea
dotnet format backend/Radar.slnx --verify-no-changes     # comprueba el formato
```

En desarrollo, el documento OpenAPI está en `/openapi/v1.json`. El health check, en `/health`.

Añade aquí cada comando nuevo en la misma PR que lo haga funcionar.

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

- El repositorio es público, con todo su historial: ningún secreto, correo personal ni cadena de conexión real.
- No hacer scraping de LinkedIn. Los datos se introducen a mano, con fecha, fuente y enlace.
- Una cifra como "3000+" es un mínimo y se marca como tal. No inventar ni estimar datos.
- No crear recursos de Azure con coste sin aprobación expresa.
- El equipo local tiene 8 GB de RAM y no usa Docker. Nada del día a día puede depender de él.
