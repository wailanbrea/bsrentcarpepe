# BSRentCar

Plataforma web + PWA para la gestión de tres unidades de negocio: **BAR**,
**CAR WASH** y **RENT CAR**, con un agente local de escritorio (Windows).

## Stack

- Backend: Laravel + PHP
- Frontend: Vue 3 + TypeScript + Inertia + Tailwind CSS
- Base de datos: MySQL 8.4 LTS
- Cache/colas: Redis
- Agente local: Kotlin + Ktor (Windows Service)
- Impresión: ESC/POS
- Fiscal: motor desacoplado (NCF / e-CF DGII)

## Estructura de módulos

Core, Finance, Fiscal, Bar, CarWash, Rental, Inventory, Reporting, Audit, Shared.

## Documentación

- `PLAN_MAESTRO_RENTCAR_BAR_CARWASH.md` — plan maestro de arquitectura y fases.
- `PROMPT_UI_4_PANTALLAS_PRINCIPALES_RENTCAR_BAR_CARWASH.md` — alcance de las 4 pantallas principales.
- `LOCAL_AI_WORKFLOW.md` — protocolo de trabajo para agentes locales.
- `docs/ARCHITECTURE.md` — arquitectura resumida.
- `CURRENT_TASK.md` — tarea activa.
- `PROJECT_STATUS.md` — estado del proyecto.
- `DECISIONS.md` — decisiones duraderas.
- `CHANGELOG_AI.md` — registro de cambios de agentes.

## Estado

Ver `PROJECT_STATUS.md`.
