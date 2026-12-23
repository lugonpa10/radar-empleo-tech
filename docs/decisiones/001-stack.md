# 001. Stack del proyecto

- **Fecha:** 2026-12-23
- **Estado:** aceptada

## Contexto

El proyecto debe demostrar lo que piden las empresas en España, poder mantenerlo una sola persona y costar lo mínimo. El equipo de desarrollo tiene 8 GB de RAM y no usa Docker. Los datos están en [`docs/mercado`](../mercado/README.md).

## Decisión

| Parte | Elección | Motivo |
|---|---|---|
| API | ASP.NET Core, .NET 10 | Hay experiencia previa con C# |
| Base de datos | SQL Server / Azure SQL | Habitual junto a .NET, con LocalDB en local y oferta gratuita en Azure |
| Front | React, TypeScript, Vite | React supera las 3000 ofertas en LinkedIn España |
| Nube | Azure | Encaja con .NET y permite empezar sin coste |
| Infraestructura | Bicep | Nativo de Azure y sin archivo de estado que guardar |
| CI/CD | GitHub Actions | Integrado con el repositorio |

## Alternativas

- **Java con Spring Boot:** tiene bastantes más ofertas (más de 5000 frente a 908). Se descarta por la curva de entrada, no por la demanda.
- **AWS:** más pedida que Azure en Tecnoempleo (722 frente a 482), pero más compleja para empezar.
- **PostgreSQL:** buena opción técnica. Pesa más la cercanía de SQL Server a las ofertas de .NET.
- **Terraform:** más portable que Bicep, a cambio de gestionar su estado.

## Consecuencias

- La API y la base de datos se duermen sin tráfico, así que la primera visita será lenta y el front debe explicarlo.
- Docker se usa en CI y en producción, no en local.
