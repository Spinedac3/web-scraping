# Tracker — Instrucciones para agentes

Tracker de precios open source (referencia: video "Hice un Tracker de Precios de Amazon con Decodo"). Single-user, local-first. Monitorea precios de productos en Amazon (y posiblemente otros retailers), guarda histórico, dispara alertas cuando un precio cae bajo un umbral.

> Este archivo es el contrato base entre vos (developer) y cualquier agente IA que toque este repo. Detalles operativos van en `.claude/skills/` — esto solo identidad + stack + no-negociables.

---

## 1. Stack

**Backend** (Python)
- Python 3.12+ gestionado con **uv** (`uv venv`, `uv add`, `uv run`)
- **FastAPI** para la API REST
- **Scrapy** y/o **Playwright** para scraping (Playwright para páginas JS-heavy como Amazon)
- **APScheduler** o cron para corridas periódicas
- **SQLAlchemy 2.0** + **Alembic** (migraciones)
- DB: **SQLite** (`backend/data/tracker.sqlite`) en local. Migrar a Postgres si crece.
- Testing: **pytest** + **pytest-asyncio** + **httpx** (client de tests). VCR.py para fixtures de respuestas HTTP.
- Notificaciones: adaptadores conectables (Telegram, Discord, ntfy.sh, email).

**Frontend** (React)
- React 19 + Vite 6
- TypeScript strict (`"strict": true` en tsconfig)
- TanStack Query para data fetching + caché
- Zod para validación de schemas (compartidos con backend vía OpenAPI)
- Gráficos de historial: **Recharts** o **visx** (decidir en primera feature de UI)
- Testing: Vitest + React Testing Library + Playwright (E2E)
- Estilo: a definir en primera feature de UI (probable Tailwind)

**Local-first**: todo corre en localhost. Sin deploy hasta validar flujo end-to-end de scraping + alertas.

---

## 2. Estructura del repo

```
Tracker/
├── backend/                  # FastAPI + scraping + scheduler
│   ├── src/
│   ├── tests/
│   ├── alembic/
│   ├── data/                 # SQLite + fixtures (gitignored)
│   └── pyproject.toml
├── frontend/                 # React + Vite app
│   ├── src/
│   ├── tests/
│   └── package.json
├── .claude/
│   ├── skills/               # Detalles operativos (TDD, conventions, patrones)
│   └── settings.json         # Permisos + hooks
├── .atl/                     # Artifacts SDD (no commitear durante WIP)
│   ├── proposal/
│   ├── spec/
│   ├── design/
│   ├── tasks/
│   ├── verify-reports/
│   └── archive/              # Sí commitear (decisiones congeladas)
├── .engram/config.json       # Memoria persistente del proyecto
├── AGENTS.md                 # Este archivo
└── README.md
```

Backend y frontend aún no inicializados. Se incorporan vía flujo SDD en la primera feature.

---

## 3. No-negociables

Estos son los principios que el agente NUNCA debe romper sin pedirme aprobación explícita:

1. **TDD obligatorio en código de negocio**. Red → Green → Triangulate → Refactor. TDD-Guard está activo. Si necesitás saltarlo (ej: hotfix), pedí permiso.
2. **Coverage 100/80/0**: parsers de precios y lógica de alertas 100%, resto del proyecto 80%, scaffolding/infra 0%.
3. **Nunca commitear directo a main**. Trabajar siempre en feature branches: `feat/<scope>`, `fix/<scope>`, `refactor/<scope>`.
4. **Conventional Commits** obligatorio. Formato: `tipo(scope): titulo corto — contexto + problema + solución + impacto`.
5. **Nunca pushear `.env`, `tracker.sqlite`, fixtures con datos personales, credenciales de proxy/API, ni tokens de bots.** El `.gitignore` debe protegerlos.
6. **Cada feature pasa por SDD completo** (ver Sección 4). No "voy a tocar esto rapidito" sin proposal+spec+design.
7. **No instalar dependencias sin justificación**. Cada `uv add` o `npm install` requiere mención del por qué en el commit message.
8. **Backend y frontend son módulos independientes**. Frontend NUNCA hace queries directas a SQLite — siempre vía API.
9. **Tests primero, código después**. Si el agente escribe código sin test, TDD-Guard bloquea (esperado).
10. **Scraping responsable**:
    - Respetar `robots.txt` salvo decisión explícita documentada en `.atl/archive/`.
    - Rate-limit obligatorio en cualquier scraper (mínimo 1 request/3s por dominio).
    - User-Agent identificable, no falsificar headers para evadir detección de forma agresiva.
    - Si Amazon bloquea, parar y documentar — no escalar evasión sin discusión.
11. **No guardar HTML completo de páginas scrapeadas** en el repo. Solo el dato extraído. Si hace falta fixture para tests, anonimizar.
12. **Si dudás, preguntá**. Mejor pausar 30 segundos que generar deuda técnica o un ban de IP.

---

## 4. Workflow SDD

Cada feature mediana o grande sigue las fases definidas en `C:\Users\Samuel\Downloads\Curso\FLUJO_DESARROLLO_HARNESSES.md`:

```
init → explore → propose → (spec ‖ design) → tasks → apply → verify → review → delivery → archive
```

**Artifacts por fase** en `.atl/<fase>/<feature-name>.md`. Al cerrar feature, mover proposal+spec+design+tasks+verify-report a `.atl/archive/<feature-name>/`.

**Bug fix puntual o cambio <2 archivos**: podés saltar a Fase 5 (Apply) directo, pero con test primero (TDD).

**Modelo por defecto** (Max $100 — disciplina importa):
- Default: **Sonnet 4.6** (`claude-sonnet-4-6`).
- Opus solo en: plan mode antes de implementar feature compleja, debugging de selectores que Sonnet no resuelve en 2 intentos, decisión arquitectónica (ej: elegir estrategia anti-bloqueo).

---

## 5. Estándares de calidad

### Backend (Python)
- **Ruff** para lint + format (configurado en `pyproject.toml`).
- **mypy strict** para type checking.
- Routers FastAPI delgados → lógica en services / use cases.
- Migrations reversibles (`alembic downgrade -1` debe funcionar).
- Validación con Pydantic models, no dicts crudos.
- Tests `unit/` para parsers y lógica pura, `integration/` para endpoints + DB real (SQLite en memoria), `scraping/` con VCR para responses grabadas.
- Scrapers en módulos por retailer: `src/scrapers/amazon.py`, `src/scrapers/<retailer>.py`. Interfaz común (`BaseScraper`).

### Frontend (React)
- Componentes funcionales únicamente (no class components).
- Container/Presentational pattern donde aplique.
- No `useEffect` para data fetching → siempre TanStack Query.
- Tipos explícitos, no `any` (ESLint enforced).
- Tests por componente crítico (no por cada div).
- Cliente API generado desde OpenAPI del backend (opcional pero recomendado).

---

## 6. Convenciones de commits y PRs

**Conventional Commits**:
```
feat(scraper-amazon): add price extraction from product detail page

- Parser lee #priceblock_ourprice y fallbacks (#priceblock_dealprice, .a-price)
- Maneja precios con/sin decimales y separador de miles
- Test cubre 4 layouts reales (anonimizados en tests/fixtures/amazon/)
- Impact: desbloquea endpoint POST /products/track
```

**Scopes posibles**: `api`, `scraper-amazon`, `scraper-<retailer>`, `scheduler`, `alerts`, `db`, `ui`, `infra`, `tests`, `docs`.

**PRs**: cada PR debe linkear al artifact SDD correspondiente (`.atl/archive/<feature>/`) o explicar por qué fue trivial.

---

## 7. Permisos / seguridad

Cosas que el agente NUNCA debe ejecutar sin pedir:
- `rm -rf` de cualquier carpeta
- `git push --force`
- `git reset --hard` que afecte commits no propios
- `alembic downgrade base` (destruye schema)
- Borrar `backend/data/tracker.sqlite` o cualquier `.sqlite`
- `uv add` o `npm install` global
- Modificar `uv.lock` o `package-lock.json` sin justificación
- Tocar `.env` (siempre via `.env.example`)
- Ejecutar scrapers contra Amazon real desde la sesión (usar fixtures VCR salvo decisión explícita)

**Comandos siempre OK**:
- Lectura (cualquier `read`, `cat`, `ls`, `grep`)
- Tests (`uv run pytest`, `npm test`)
- Build (`npm run build`, `uv sync`)
- Format/lint (`uv run ruff check`, `uv run ruff format`, `npm run lint`)
- Git: `status`, `diff`, `log`, `add`, `commit` (con conventional format), `branch`, `checkout` (a branches existentes)

---

## 8. Skills cargadas (lazy)

Las skills viven en `.claude/skills/` y se cargan solo cuando el trigger aplica. Lista esperada (se construyen on-demand, no todas a la vez):

- `fastapi-conventions/` — routers, dependencies, services, repos
- `scraping-patterns/` — Scrapy vs Playwright, rotación, retries, VCR fixtures
- `react-patterns/` — TanStack Query, Container/Presenter, custom hooks
- `testing/` — pytest setups, factories, VCR, Vitest patterns
- `sdd-workflow/` — cómo pasar de proposal → spec → design → tasks
- `commit-conventions/` — formato exacto de commits con ejemplos
- `anti-blocking/` — estrategias de proxies/rotación documentadas (sólo lo aplicado, sin recetas para evadir agresivamente)

**Cuándo crear nueva skill**: cuando un patrón se repite ≥3 veces en el código y vale documentarlo en lugar de re-explicarlo.

---

## 9. Memoria persistente (Engram)

Engram está activo. Úsalo para:
- **Guardar**: decisiones técnicas con su "por qué" (ej: "elegí Playwright vs Scrapy para Amazon por X"), aprendizajes no obvios (selectores que cambian, comportamiento anti-bot observado), dependencias externas descubiertas.
- **NO guardar**: estado de tarea actual (eso es TaskCreate), pasos de implementación (eso es git log), código (eso vive en archivos).

**Disciplina**: ratio reads:writes ≥ 3:1. Si guardás algo, después leelo. Si no, la memoria es costo neto.

---

## 10. Cómo arranca cada sesión

Cuando abrís Claude Code en este repo, el flujo esperado de SessionStart:

1. Engram carga memorias relevantes del proyecto.
2. TDD-Guard se activa para PreToolUse.
3. Vos abrís plan mode (Shift+Tab x2) antes de pedir cualquier implementación >1 archivo.
4. Si la tarea es feature nueva → arrancás Fase 1 SDD (idea → PRD).
5. Si la tarea es bug fix → arrancás directo en Fase 5 con test primero.

---

## 11. Métricas que importan

Trackeadas con `ccusage` semanalmente:

- Costo diario promedio: target < $10/día activo (Max $100 alcanza)
- % contexto del orquestador al cerrar sesión: target < 20%
- Bugs encontrados por fase Verify: target ≥ 1/feature
- Ratio reads:writes Engram: target ≥ 3:1
- **Específicas del dominio**: % de scrapes exitosos por día (target > 90% en local), latencia p95 de scraping (target < 10s), tasa de falsos positivos en alertas (target < 5%)

Si alguna métrica se desvía 2 semanas seguidas, revisar setup.
