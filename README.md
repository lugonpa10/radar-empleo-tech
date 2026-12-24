# Radar de empleo tech

[![CI](https://github.com/lugonpa10/radar-empleo-tech/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/lugonpa10/radar-empleo-tech/actions/workflows/ci.yml)

Qué tecnologías piden las empresas en España y cómo evoluciona esa demanda, junto con la bitácora de cómo se construye esta web.

> **Estado:** en construcción, fase 1. Todavía no hay versión publicada.

## Por qué existe

Es un proyecto de portafolio que recorre el ciclo completo de un producto real: investigación, diseño, API, base de datos, front, tests, integración continua y despliegue en la nube. El proceso es público en los issues, las pull requests y la [bitácora](docs/bitacora).

## Stack

ASP.NET Core (.NET 10), SQL Server, React con TypeScript, GitHub Actions y Azure. Los motivos están en la [decisión 001](docs/decisiones/001-stack.md).

## Hoja de ruta

- [x] **0. Cimientos:** repositorio, normas de trabajo y datos de mercado
- [ ] **1. API:** esqueleto e integración continua
- [ ] **2. Base de datos:** modelo, migraciones y datos iniciales
- [ ] **3. Front:** radar, detalle de tecnología y bitácora
- [ ] **4. Producción:** primer despliegue en Azure
- [ ] **5. Administración:** login y gestión de datos
- [ ] **6. Calidad:** pruebas de extremo a extremo y versión 1.0

## Datos

Los recuentos se recogen a mano, con fecha y enlace. Conviene leer sus [límites](docs/mercado/README.md) antes de sacar conclusiones.

## Desarrollo con IA

El proyecto se desarrolla con ayuda de Claude Code. Las normas que sigue están en [`AGENTS.md`](AGENTS.md) y [`CLAUDE.md`](CLAUDE.md).
