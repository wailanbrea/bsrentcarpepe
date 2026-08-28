# Decisiones

Decisiones duraderas del proyecto. Registrar aquí las decisiones arquitectónicas
y de diseño que deben respetarse en tareas futuras.

---

## DECISION-001 — Plataforma modular única

Una sola plataforma web con tres módulos de negocio: BAR, CAR WASH y RENT CAR.
Los tres comparten el núcleo de usuarios, clientes, sucursales, pagos, cajas,
cuentas, finanzas, fiscal, auditoría, reportes y configuración.

Motivo:
Evita duplicar el núcleo transaccional y fiscal en tres sistemas separados.

## DECISION-002 — Stack tecnológico

- Backend: Laravel + PHP.
- Frontend: Vue 3 + TypeScript + Inertia + Tailwind CSS.
- Base de datos: MySQL 8.4 LTS.
- Cache/colas: Redis.
- Agente local: Kotlin + Ktor como Windows Service.
- Impresión: ESC/POS.
- Fiscal: motor desacoplado para NCF / e-CF DGII.

Motivo:
Definido en `PLAN_MAESTRO_RENTCAR_BAR_CARWASH.md`.

## DECISION-003 — Estilo de arquitectura

Monolito modular + Domain Events + Queue Workers.

Módulos:
Core, Finance, Fiscal, Bar, CarWash, Rental, Inventory, Reporting, Audit, Shared.

Motivo:
Permite mantener límites claros entre módulos y evitar acoplamiento directo.

## DECISION-004 — Regla fiscal

La lógica fiscal no se coloca dentro de Bar, CarWash ni Rental.
Se usa la cadena de eventos:

```text
CommercialOperationCompleted
        ↓
FiscalDocumentRequested
        ↓
Fiscal Engine
```

Motivo:
Desacopla la fiscalidad (NCF / e-CF DGII) de los módulos de negocio.

## DECISION-005 — Flujo de trabajo del agente

El agente trabaja bajo `LOCAL_AI_WORKFLOW.md`:
- `CURRENT_TASK.md` manda; no avanzar a otra tarea por iniciativa propia.
- Contexto reducido: leer solo lo mínimo necesario.
- Commits pequeños, una tarea por commit.

Motivo:
Permite que una IA local programe el proyecto sin cargar el repositorio completo.
