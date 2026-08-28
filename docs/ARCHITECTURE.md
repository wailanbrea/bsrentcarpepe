# Arquitectura

Resumen de la arquitectura del proyecto. El detalle completo está en
`PLAN_MAESTRO_RENTCAR_BAR_CARWASH.md`.

## Visión

Plataforma web + PWA única que gestiona tres unidades de negocio — **BAR**,
**CAR WASH** y **RENT CAR** — sobre un núcleo transaccional, financiero y
fiscal compartido.

## Componentes

| Componente | Tecnología | Rol |
|---|---|---|
| Web App | Laravel + PHP | API, controladores, negocio |
| Frontend | Vue 3 + TypeScript + Inertia + Tailwind CSS | UI + PWA |
| Base de datos | MySQL 8.4 LTS | Persistencia |
| Cache / colas | Redis | Caché, colas, sesiones |
| Agente local | Kotlin + Ktor (Windows Service) | Punto de venta local, impresoras ESC/POS |
| Motor fiscal | Laravel (módulo Fiscal) | NCF / e-CF DGII, desacoplado |

## Estilo

Monolito modular + Domain Events + Queue Workers.

Módulos:
- **Core** — usuarios, roles, sucursales, unidades de negocio.
- **Finance** — pagos, cajas, cuentas, depósitos, ingresos.
- **Fiscal** — NCF / e-CF DGII, motor fiscal.
- **Bar** — operaciones del bar.
- **CarWash** — operaciones del car wash.
- **Rental** — operaciones de rent car.
- **Inventory** — inventario.
- **Reporting** — reportes.
- **Audit** — auditoría.
- **Shared** — utilidades transversales.

## Reglas clave

### Seguridad
- RBAC + scope por empresa, sucursal y unidad de negocio.
- Menús y datos visibles según permisos del usuario.

### Fiscalidad
- La lógica fiscal vive en el módulo **Fiscal**, no en Bar, CarWash ni Rental.
- Cadena de eventos:

```text
CommercialOperationCompleted
        ↓
FiscalDocumentRequested
        ↓
Fiscal Engine
```

### Reglas financieras
- `Venta ≠ Pago`
- `Pago ≠ Cash Movement`
- `Caja ≠ Cuenta financiera`
- `Depósito ≠ Ingreso`
- `Factura ≠ Pago`

### Dinero
- Nunca usar `FLOAT` para montos.
- Usar `DECIMAL` en base de datos y `integer` (centavos) o librería de dinero en código.
