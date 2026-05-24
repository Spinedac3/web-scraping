# Tracker

Tracker de precios open source para Amazon (y otros retailers, extensible). Single-user, local-first. Inspirado en el video "Hice un Tracker de Precios de Amazon con Decodo" pero construido con stack 100% open source.

## Stack

- **Backend**: Python 3.12 + FastAPI + Scrapy/Playwright + SQLAlchemy + SQLite + pytest
- **Frontend**: React 19 + Vite 6 + TypeScript + TanStack Query + Vitest

## Estado

🚧 Scaffolding inicial. Primer commit (meta-estructura SDD). Backend y frontend aún no inicializados — se incorporan vía flujo SDD en la primera feature.

## Para agentes IA

Leer `AGENTS.md` antes de tocar cualquier archivo. Define no-negociables, workflow SDD, permisos, y reglas específicas de scraping responsable.

## Docs de referencia

- `AGENTS.md` — contrato con agentes
- `.atl/archive/` — decisiones congeladas (se llena con cada feature SDD)
- `C:\Users\Samuel\Downloads\Curso\FLUJO_DESARROLLO_HARNESSES.md` — flujo end-to-end de referencia
- `C:\Users\Samuel\Downloads\Curso\STACK_REAL.md` — stack y herramientas
- `C:\Users\Samuel\Downloads\Curso\PLANTILLA_INYECTAR_FLUJO.md` — plantilla que originó este scaffold
