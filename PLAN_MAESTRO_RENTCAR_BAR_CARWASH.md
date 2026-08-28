# PLAN MAESTRO DE ARQUITECTURA Y DESARROLLO
## Rent Car + Car Wash + Bar + POS + Caja + Facturación Electrónica

**Versión:** 1.0  
**Arquitectura objetivo:** Web + PWA + Agente local Windows  
**Backend:** Laravel + PHP  
**Frontend:** Vue 3 + TypeScript + Inertia + Tailwind CSS  
**Base de datos:** MySQL 8.4 LTS  
**Cache / colas:** Redis  
**Agente local:** Kotlin + Ktor como Windows Service  
**Impresión:** ESC/POS  
**Fiscal:** motor desacoplado para NCF / e-CF DGII  
**Arquitectura:** Monolito modular + Domain Events + Queue Workers  
**Seguridad:** RBAC + Scope por empresa, sucursal y unidad de negocio  

---

# 1. OBJETIVO GENERAL

Construir una plataforma empresarial única para administrar:

- Rent Car.
- Lavado de vehículos.
- Bar / POS.
- Inventarios.
- Cajas.
- Cuentas financieras.
- Clientes.
- Empleados.
- Gastos.
- Rentabilidad.
- Auditoría.
- Facturación fiscal.
- Facturación electrónica e-CF.
- Impresión térmica.
- Gaveta de efectivo.
- Operación parcial sin Internet.
- Administración central mediante dashboard.

La plataforma debe separar correctamente los dominios de negocio, pero compartir el núcleo financiero, fiscal, de seguridad y de reportes.

---

# 2. PRINCIPIOS DE ARQUITECTURA

## 2.1 Regla principal

No desarrollar tres sistemas independientes.

Desarrollar una sola plataforma con módulos independientes:

```text
PLATFORM CORE
│
├── BAR
├── CAR WASH
└── RENT CAR
```

Todos comparten:

```text
Usuarios
Clientes
Sucursales
Pagos
Cajas
Cuentas
Finanzas
Fiscal
Auditoría
Reportes
Configuración
```

Pero cada dominio conserva sus propias reglas.

---

# 3. ARQUITECTURA FINAL

```text
┌────────────────────────────────────────────────────────────┐
│                        WEB PLATFORM                        │
│                                                            │
│ Laravel + PHP + Vue + TypeScript + Inertia + MySQL        │
└────────────────────────────┬───────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────────┐
│                         CORE                               │
├────────────────────────────────────────────────────────────┤
│ Organizations                                              │
│ Branches                                                   │
│ Business Units                                             │
│ Users                                                      │
│ Roles                                                      │
│ Permissions                                                │
│ RBAC + Scopes                                              │
│ Customers                                                  │
│ Employees                                                  │
│ Audit                                                      │
│ Settings                                                   │
└────────────────────────────┬───────────────────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌──────────────┐     ┌──────────────┐     ┌───────────────┐
│     BAR      │     │   CAR WASH   │     │   RENT CAR    │
├──────────────┤     ├──────────────┤     ├───────────────┤
│ POS          │     │ Orders       │     │ Fleet         │
│ Products     │     │ Services     │     │ Reservations  │
│ Recipes      │     │ Bays         │     │ Contracts     │
│ Menu         │     │ Workers      │     │ Delivery      │
│ Sales        │     │ Commissions  │     │ Return        │
│ Inventory    │     │ Queue        │     │ Inspection    │
└──────┬───────┘     └──────┬───────┘     │ Damage        │
       │                    │             │ Maintenance   │
       └────────────────────┼─────────────┴──────┬────────┘
                            │                    │
                            ▼                    ▼
                      COMMERCIAL CHARGES / BILLABLE ITEMS
                                     │
                   ┌─────────────────┴─────────────────┐
                   ▼                                   ▼
              PAYMENTS                              FISCAL
                   │                                   │
                   ▼                                   ▼
          CASH REGISTERS / ACCOUNTS                  e-CF
                   │                                   │
                   ▼                                   ▼
                LEDGER                                DGII
                   │
                   ▼
               REPORTING
```

---

# 4. HARDWARE LOCAL

```text
WEB APPLICATION
      │
      │ HTTPS
      ▼
WINDOWS POS TERMINAL
      │
      ▼
BSOLUTIONS POS AGENT
Kotlin + Ktor
      │
      ├── Thermal Printer
      ├── Cash Drawer
      ├── Barcode Scanner
      ├── Scale - Future
      └── Customer Display - Future
```

El agente local NO manejará:

- Secuencias fiscales.
- Certificados digitales DGII.
- XML fiscal.
- Envíos DGII.
- Reglas tributarias.

El agente solo manejará hardware local.

---

# 5. MODELO DE ORGANIZACIÓN

```text
Organization
  └── Branch
       └── BusinessUnit
            ├── BAR
            ├── CAR_WASH
            └── RENT_CAR
```

Ejemplo:

```text
Empresa: Brea Mobility & Bar
Sucursal: Principal

Business Units:
- BAR
- CAR_WASH
- RENT_CAR
```

---

# 6. MODELO DE SEGURIDAD

Usar:

```text
RBAC + Scope
```

Cada autorización debe considerar:

```text
Role
+
Organization
+
Branch
+
BusinessUnit
+
Permission
```

Ejemplo:

```text
Usuario: María
Rol: CASHIER
Sucursal: Principal
Unidad: BAR
```

Puede:

- Abrir caja del bar.
- Cobrar ventas del bar.
- Consultar sus ventas.
- Imprimir tickets.
- Cerrar su caja.

No puede:

- Crear contratos de Rent Car.
- Modificar vehículos.
- Administrar e-CF.
- Ver utilidades globales.
- Manipular caja de Rent Car.

---

# 7. DOMINIOS PRINCIPALES

## 7.1 Core

Responsable de:

- Empresas.
- Sucursales.
- Unidades de negocio.
- Usuarios.
- Roles.
- Permisos.
- Scopes.
- Clientes.
- Empleados.
- Configuraciones.
- Auditoría.

## 7.2 Finance

Responsable de:

- Cajas físicas.
- Sesiones de caja.
- Movimientos de caja.
- Métodos de pago.
- Cuentas financieras.
- Transferencias.
- Gastos.
- Ledger.
- Conciliaciones.

## 7.3 Fiscal

Responsable de:

- NCF.
- e-CF.
- Secuencias.
- XML.
- XSD.
- Firma digital.
- Envío.
- TrackID.
- Estados.
- Contingencia.
- Notas de crédito.
- Notas de débito.

## 7.4 Bar

Responsable de:

- Productos.
- Categorías.
- Menús.
- Recetas.
- Ingredientes.
- POS.
- Ventas.
- Inventario.
- Compras.
- Proveedores.
- Mermas.

## 7.5 Car Wash

Responsable de:

- Servicios.
- Tipo de vehículo.
- Órdenes.
- Cola.
- Bahías.
- Empleados.
- Estados.
- Comisiones.
- Vehículos.
- Lavados internos del Rent Car.

## 7.6 Rent Car

Responsable de:

- Flota.
- Vehículos.
- Tarifas.
- Reservas.
- Contratos.
- Depósitos.
- Entregas.
- Devoluciones.
- Inspecciones.
- Fotos.
- Daños.
- Cargos adicionales.
- Mantenimiento.
- Estado del vehículo.

---

# 8. REGLAS DE NEGOCIO CRÍTICAS

## 8.1 Una renta no es una venta POS

La renta mantiene su ciclo contractual.

```text
Reserva
→ Contrato
→ Depósito
→ Entrega
→ Renta activa
→ Devolución
→ Inspección
→ Cargos
→ Cierre
```

## 8.2 Un depósito no es ingreso

Ejemplo:

```text
Renta: RD$12,000
Depósito garantía: RD$5,000
```

Ingreso comercial:

```text
RD$12,000
```

Pasivo / custodia:

```text
RD$5,000
```

## 8.3 Una venta no es un pago

Deben existir entidades separadas:

```text
Commercial Operation
Payment
Fiscal Document
```

## 8.4 Pago no equivale a movimiento de gaveta

Una venta con tarjeta no incrementa efectivo.

## 8.5 No eliminar transacciones confirmadas

Usar:

```text
VOID
REFUND
REVERSAL
CREDIT_NOTE
```

Nunca borrar una transacción financiera confirmada.

## 8.6 Documento fiscal aceptado es inmutable

Las correcciones se realizan mediante mecanismos fiscales válidos.

---

# 9. MÁQUINA DE ESTADOS DEL RENT CAR

```text
AVAILABLE
  ↓
RESERVED
  ↓
RENTED
  ↓
RETURNED
  ↓
INSPECTION
  ↓
WASH_PENDING
  ↓
WASHING
  ↓
AVAILABLE
```

Rama por daño:

```text
INSPECTION
  ↓
DAMAGED
  ↓
MAINTENANCE
  ↓
WASH_PENDING
  ↓
AVAILABLE
```

---

# 10. ESTADOS DEL CAR WASH

```text
RECEIVED
→ QUEUED
→ ASSIGNED
→ WASHING
→ DETAILING
→ READY
→ PAID
→ DELIVERED
```

---

# 11. ESTADOS FISCALES

```text
DRAFT
→ GENERATED
→ VALIDATED
→ SIGNED
→ SUBMITTED
→ PROCESSING
→ ACCEPTED
```

Alternativas:

```text
REJECTED
CONTINGENCY
CANCELLED
```

---

# 12. MODELO DE CAJA

```text
CashRegister
    ↓
CashSession
    ↓
CashMovements
```

Una sesión debe tener:

- Usuario.
- Caja.
- Fecha apertura.
- Fondo inicial.
- Ventas efectivo.
- Entradas.
- Salidas.
- Retiros.
- Devoluciones.
- Conteo final.
- Efectivo esperado.
- Diferencia.
- Fecha cierre.

---

# 13. MODELO FINANCIERO

Cuentas sugeridas:

```text
Cash - Bar
Cash - Wash
Cash - Rent Car
Bank - Popular
Bank - Banreservas
Card Receivable
Transfers
Customer Deposits
Sales Revenue - Bar
Sales Revenue - Wash
Rental Revenue
Taxes Payable
Inventory
Expenses
```

---

# 14. FACTURACIÓN ELECTRÓNICA

Crear una interfaz:

```text
FiscalGateway
```

Implementaciones posibles:

```text
DgiiDirectGateway
CertifiedProviderGateway
LegacyNcfGateway
```

Esto evita acoplar toda la aplicación a un proveedor fiscal.

---

# 15. ESTRUCTURA DE CARPETAS

```text
app/
├── Core/
├── Finance/
├── Fiscal/
├── Bar/
├── CarWash/
├── Rental/
├── Inventory/
├── Reporting/
├── Audit/
└── Shared/
```

Cada módulo debe contener cuando aplique:

```text
Domain/
Application/
Infrastructure/
Http/
Policies/
Events/
Listeners/
Jobs/
DTOs/
Enums/
Tests/
```

---

# 16. REGLAS PARA IA DE BAJO CONTEXTO

Cada IA debe trabajar únicamente una tarea del TODO.

Antes de modificar código debe leer:

```text
PROJECT_STATUS.md
ARCHITECTURE.md
CURRENT_TASK.md
DECISIONS.md
```

Al terminar debe actualizar:

```text
PROJECT_STATUS.md
CURRENT_TASK.md
CHANGELOG_AI.md
```

Cada tarea debe incluir:

1. Objetivo.
2. Archivos permitidos.
3. Archivos prohibidos.
4. Requisitos.
5. Criterios de aceptación.
6. Pruebas.
7. Resultado.
8. Estado final.

No avanzar a la siguiente tarea si las pruebas fallan.

---

# 17. DOCUMENTOS DE CONTROL OBLIGATORIOS

Crear en raíz:

```text
/docs
```

Archivos:

```text
docs/ARCHITECTURE.md
docs/DATABASE.md
docs/PERMISSIONS.md
docs/FISCAL.md
docs/POS_AGENT.md
docs/OFFLINE.md
docs/API.md
docs/TESTING.md
docs/DEPLOYMENT.md

PROJECT_STATUS.md
CURRENT_TASK.md
DECISIONS.md
CHANGELOG_AI.md
```

---

# 18. FORMATO DE CURRENT_TASK.md

```markdown
# Current Task

ID: PHASE-XX-TASK-XXX

## Objective

...

## Allowed Files

...

## Forbidden Files

...

## Requirements

...

## Acceptance Criteria

- [ ] ...
- [ ] ...

## Tests

...

## Result

PENDING
```

---

# 19. PLAN DE DESARROLLO PASO A PASO

---

# FASE 00 — PREPARACIÓN DEL PROYECTO

## TASK 00.001 — Crear repositorio

- [ ] Crear repositorio Git.
- [ ] Crear rama `main`.
- [ ] Crear rama `develop`.
- [ ] Configurar `.gitignore`.
- [ ] Crear `README.md`.
- [ ] Crear carpeta `docs`.
- [ ] Crear `PROJECT_STATUS.md`.
- [ ] Crear `CURRENT_TASK.md`.
- [ ] Crear `DECISIONS.md`.
- [ ] Crear `CHANGELOG_AI.md`.
- [ ] Realizar commit inicial.

### Aceptación

- [ ] Repositorio limpio.
- [ ] Documentos existentes.
- [ ] Commit creado.

---

## TASK 00.002 — Crear proyecto Laravel

- [ ] Crear proyecto Laravel.
- [ ] Verificar versión PHP compatible.
- [ ] Configurar `.env.example`.
- [ ] Configurar timezone `America/Santo_Domingo`.
- [ ] Configurar locale español.
- [ ] Ejecutar aplicación.
- [ ] Ejecutar pruebas iniciales.

### Aceptación

- [ ] Laravel carga correctamente.
- [ ] Suite inicial pasa.

---

## TASK 00.003 — Configurar MySQL

- [ ] Crear base de datos.
- [ ] Crear usuario MySQL dedicado.
- [ ] Configurar credenciales.
- [ ] Probar conexión.
- [ ] Ejecutar migraciones Laravel.
- [ ] Confirmar charset `utf8mb4`.
- [ ] Confirmar timezone.

---

## TASK 00.004 — Instalar frontend

- [ ] Instalar Vue.
- [ ] Instalar TypeScript.
- [ ] Instalar Inertia.
- [ ] Instalar Tailwind.
- [ ] Configurar Vite.
- [ ] Crear layout base.
- [ ] Compilar.
- [ ] Ejecutar pruebas frontend básicas.

---

## TASK 00.005 — Configurar Redis

- [ ] Instalar/configurar Redis.
- [ ] Configurar Laravel Cache.
- [ ] Configurar Laravel Queue.
- [ ] Crear queue `default`.
- [ ] Crear queue `fiscal`.
- [ ] Crear queue `notifications`.
- [ ] Probar job simple.

---

## TASK 00.006 — Configurar calidad

- [ ] Laravel Pint.
- [ ] PHPStan o equivalente.
- [ ] ESLint.
- [ ] TypeScript strict.
- [ ] Formatter frontend.
- [ ] Tests backend.
- [ ] Tests frontend.
- [ ] Scripts de calidad.

---

## TASK 00.007 — CI inicial

- [ ] Crear pipeline.
- [ ] Ejecutar backend tests.
- [ ] Ejecutar static analysis.
- [ ] Ejecutar frontend build.
- [ ] Ejecutar lint.
- [ ] Bloquear merge si falla.

---

# FASE 01 — CORE ORGANIZACIONAL

## TASK 01.001 — Tabla organizations

Campos mínimos:

```text
id
uuid
legal_name
commercial_name
rnc
phone
email
address
status
created_at
updated_at
```

- [ ] Crear migration.
- [ ] Crear model.
- [ ] Crear factory.
- [ ] Crear tests.

---

## TASK 01.002 — CRUD organizations

- [ ] Index.
- [ ] Create.
- [ ] Store.
- [ ] Edit.
- [ ] Update.
- [ ] Disable.
- [ ] Validation.
- [ ] Policies.
- [ ] Tests.

---

## TASK 01.003 — Tabla branches

Campos:

```text
organization_id
name
code
phone
email
address
status
```

- [ ] Migration.
- [ ] Model.
- [ ] Relations.
- [ ] Factory.
- [ ] Tests.

---

## TASK 01.004 — CRUD branches

- [ ] Index.
- [ ] Create.
- [ ] Store.
- [ ] Edit.
- [ ] Update.
- [ ] Disable.
- [ ] Policies.
- [ ] Tests.

---

## TASK 01.005 — Business Units

Tipos iniciales:

```text
BAR
CAR_WASH
RENT_CAR
ADMINISTRATION
```

- [ ] Crear tabla.
- [ ] Asociar a branch.
- [ ] Crear enum.
- [ ] Crear UI.
- [ ] Permitir activar/desactivar.

---

# FASE 02 — USUARIOS, ROLES Y SCOPES

## TASK 02.001 — Usuarios

- [ ] Revisar tabla users.
- [ ] Agregar organization.
- [ ] Agregar status.
- [ ] Agregar last_login.
- [ ] Crear profile.
- [ ] Tests.

---

## TASK 02.002 — Roles

Roles iniciales:

```text
OWNER
ADMIN
MANAGER
CASHIER
BAR_STAFF
WASH_OPERATOR
WASH_SUPERVISOR
RENTAL_AGENT
INVENTORY_MANAGER
ACCOUNTANT
```

- [ ] Tabla roles.
- [ ] Seed inicial.
- [ ] UI gestión.

---

## TASK 02.003 — Permissions

Crear permisos por dominio.

Ejemplo:

```text
bar.pos.use
bar.sale.view
bar.sale.void

wash.order.create
wash.order.update

rental.contract.create
rental.contract.close

cash.session.open
cash.drawer.open

fiscal.document.view
fiscal.credit_note.create
```

- [ ] Tabla.
- [ ] Seeds.
- [ ] UI.

---

## TASK 02.004 — User Roles

- [ ] Relación user-role.
- [ ] Asignación.
- [ ] Revocación.
- [ ] Tests.

---

## TASK 02.005 — Scopes

Crear scopes por:

```text
organization
branch
business_unit
```

- [ ] Modelo.
- [ ] Middleware.
- [ ] Query scopes.
- [ ] Tests.

---

## TASK 02.006 — Policies

- [ ] Organization Policy.
- [ ] Branch Policy.
- [ ] BusinessUnit Policy.
- [ ] Finance Policy.
- [ ] Fiscal Policy.
- [ ] Bar Policy.
- [ ] CarWash Policy.
- [ ] Rental Policy.

---

## TASK 02.007 — UI adaptada por permisos

- [ ] Ocultar menú no autorizado.
- [ ] Ocultar acciones.
- [ ] Mantener control backend.
- [ ] Probar acceso URL manual.
- [ ] Confirmar 403.

---

# FASE 03 — CLIENTES Y EMPLEADOS

## TASK 03.001 — Customers

Campos:

```text
type
name
document_type
document_number
rnc
phone
email
address
notes
```

- [ ] Migration.
- [ ] Model.
- [ ] CRUD.
- [ ] Search.
- [ ] Tests.

---

## TASK 03.002 — Vehículos de clientes

- [ ] Tabla customer_vehicles.
- [ ] Placa.
- [ ] Marca.
- [ ] Modelo.
- [ ] Año.
- [ ] Color.
- [ ] Tipo.
- [ ] Relación cliente.
- [ ] Historial lavado.

---

## TASK 03.003 — Employees

- [ ] Tabla employees.
- [ ] Vincular opcionalmente a user.
- [ ] Área.
- [ ] Puesto.
- [ ] Estado.
- [ ] Fecha entrada.
- [ ] Datos básicos.
- [ ] CRUD.

---

# FASE 04 — NÚCLEO FINANCIERO

## TASK 04.001 — Payment Methods

Tipos:

```text
CASH
CARD
TRANSFER
CREDIT
MIXED
```

- [ ] Tabla.
- [ ] Enum.
- [ ] Seeds.
- [ ] Configuración.

---

## TASK 04.002 — Financial Accounts

- [ ] Tabla accounts.
- [ ] Tipo de cuenta.
- [ ] Moneda.
- [ ] Balance inicial.
- [ ] Estado.
- [ ] Relación sucursal.

---

## TASK 04.003 — Cash Registers

- [ ] Tabla cash_registers.
- [ ] Código.
- [ ] Nombre.
- [ ] Branch.
- [ ] BusinessUnit.
- [ ] Estado.
- [ ] Terminal opcional.

---

## TASK 04.004 — Cash Sessions

- [ ] Tabla.
- [ ] Apertura.
- [ ] Fondo.
- [ ] Usuario.
- [ ] Estado OPEN/CLOSED.
- [ ] Cierre.
- [ ] Conteo.
- [ ] Diferencia.

---

## TASK 04.005 — Cash Movements

Tipos:

```text
OPENING
SALE
CASH_IN
CASH_OUT
WITHDRAWAL
REFUND
REVERSAL
CLOSING
```

- [ ] Tabla.
- [ ] Validaciones.
- [ ] Auditoría.
- [ ] Tests.

---

## TASK 04.006 — Abrir caja

- [ ] UI.
- [ ] Permiso.
- [ ] Validar ninguna sesión activa conflictiva.
- [ ] Registrar fondo.
- [ ] Registrar auditoría.

---

## TASK 04.007 — Cerrar caja

- [ ] Calcular esperado.
- [ ] Capturar contado.
- [ ] Calcular diferencia.
- [ ] Requerir motivo si diferencia supera tolerancia.
- [ ] Cerrar.
- [ ] Bloquear movimientos posteriores.

---

## TASK 04.008 — Payments

- [ ] Tabla payments.
- [ ] source_type.
- [ ] source_id.
- [ ] amount.
- [ ] payment_method.
- [ ] financial_account.
- [ ] status.
- [ ] reference.

---

## TASK 04.009 — Pago mixto

- [ ] UI división.
- [ ] Validar suma.
- [ ] Registrar múltiples payments.
- [ ] Afectar cuentas correctas.
- [ ] Tests.

---

## TASK 04.010 — Transferencias entre cuentas

- [ ] Crear transfer.
- [ ] Debitar origen.
- [ ] Acreditar destino.
- [ ] Auditoría.
- [ ] Reversión.

---

## TASK 04.011 — Expenses

- [ ] Categorías.
- [ ] Gasto.
- [ ] BusinessUnit.
- [ ] Branch.
- [ ] Cuenta origen.
- [ ] Comprobante.
- [ ] Auditoría.

---

# FASE 05 — LEDGER

## TASK 05.001 — Chart of Accounts mínimo

- [ ] Assets.
- [ ] Liabilities.
- [ ] Revenue.
- [ ] Expenses.
- [ ] Taxes.
- [ ] Customer Deposits.

---

## TASK 05.002 — Journal Entries

- [ ] journal_entries.
- [ ] journal_lines.
- [ ] debit.
- [ ] credit.
- [ ] balance validation.
- [ ] source_type.
- [ ] source_id.

---

## TASK 05.003 — Venta Bar → Ledger

- [ ] Cash/Card/Transfer.
- [ ] Revenue.
- [ ] Taxes.
- [ ] Cost of goods.
- [ ] Inventory.

---

## TASK 05.004 — Depósito Rent Car → Ledger

- [ ] Debit cash/bank.
- [ ] Credit customer deposits.
- [ ] No revenue.

---

## TASK 05.005 — Devolución depósito

- [ ] Debit customer deposits.
- [ ] Credit cash/bank.
- [ ] Soportar aplicación parcial.

---

# FASE 06 — INVENTARIO GENERAL

## TASK 06.001 — Warehouses

Tipos:

```text
BAR
WASH
MAINTENANCE
GENERAL
```

- [ ] Tabla.
- [ ] Sucursal.
- [ ] Estado.

---

## TASK 06.002 — Inventory Items

- [ ] SKU.
- [ ] Barcode.
- [ ] Name.
- [ ] Unit.
- [ ] Cost.
- [ ] Min stock.
- [ ] Track inventory.
- [ ] Active.

---

## TASK 06.003 — Inventory Balances

- [ ] Por almacén.
- [ ] Cantidad.
- [ ] Costo promedio.
- [ ] Tests.

---

## TASK 06.004 — Inventory Movements

Tipos:

```text
PURCHASE
SALE
CONSUMPTION
TRANSFER
ADJUSTMENT
WASTE
RETURN
```

- [ ] Tabla.
- [ ] Auditoría.
- [ ] Motivo obligatorio para ajustes.

---

## TASK 06.005 — Transferencias almacén

- [ ] Origen.
- [ ] Destino.
- [ ] Cantidad.
- [ ] Validación stock.
- [ ] Confirmación.

---

## TASK 06.006 — Conteo físico

- [ ] Crear sesión conteo.
- [ ] Capturar cantidades.
- [ ] Comparar teórico.
- [ ] Mostrar diferencia.
- [ ] Aprobar ajuste.

---

# FASE 07 — MÓDULO BAR

## TASK 07.001 — Categorías Bar

- [ ] CRUD.
- [ ] Orden.
- [ ] Estado.

---

## TASK 07.002 — Productos Bar

- [ ] Producto.
- [ ] Precio.
- [ ] Costo.
- [ ] Impuesto.
- [ ] Categoría.
- [ ] Código de barras.
- [ ] Inventariable.
- [ ] Estado.

---

## TASK 07.003 — Menú POS

- [ ] Categorías.
- [ ] Productos.
- [ ] Búsqueda.
- [ ] Favoritos.
- [ ] Botones táctiles.

---

## TASK 07.004 — Recetas

- [ ] Recipe.
- [ ] Recipe ingredients.
- [ ] Cantidades.
- [ ] Unidad.
- [ ] Costo calculado.

---

## TASK 07.005 — Venta Bar

- [ ] Crear sale.
- [ ] Crear items.
- [ ] Calcular subtotal.
- [ ] Impuesto.
- [ ] Descuento.
- [ ] Total.
- [ ] Estado.

---

## TASK 07.006 — Cobro Bar

- [ ] Seleccionar método.
- [ ] Pago mixto.
- [ ] Registrar payments.
- [ ] Afectar caja.
- [ ] Generar evento.
- [ ] Imprimir.

---

## TASK 07.007 — Descuento

- [ ] Permiso.
- [ ] Límites.
- [ ] Motivo.
- [ ] Auditoría.

---

## TASK 07.008 — Anulación

- [ ] Permiso.
- [ ] Motivo.
- [ ] Reversión inventario.
- [ ] Reversión financiera.
- [ ] Auditoría.

---

## TASK 07.009 — Consumo por receta

- [ ] Evento sale completed.
- [ ] Descontar ingredientes.
- [ ] Registrar movimientos.
- [ ] Validar idempotencia.

---

## TASK 07.010 — Merma

- [ ] Registrar merma.
- [ ] Producto.
- [ ] Cantidad.
- [ ] Motivo.
- [ ] Usuario.
- [ ] Costo.

---

# FASE 08 — POS UX

## TASK 08.001 — Layout POS

- [ ] Pantalla completa.
- [ ] Categorías izquierda/superior.
- [ ] Productos grandes.
- [ ] Carrito.
- [ ] Total visible.
- [ ] Botón cobrar.

---

## TASK 08.002 — Búsqueda producto

- [ ] Nombre.
- [ ] SKU.
- [ ] Barcode.

---

## TASK 08.003 — Scanner

- [ ] Capturar teclado-scanner.
- [ ] Buscar barcode.
- [ ] Agregar al carrito.
- [ ] Manejar producto no encontrado.

---

## TASK 08.004 — Cliente POS

- [ ] Buscar cliente.
- [ ] Crear rápido.
- [ ] Asociar venta.
- [ ] RNC opcional.

---

## TASK 08.005 — Reimpresión

- [ ] Permiso.
- [ ] Registrar auditoría.
- [ ] No duplicar operación fiscal.

---

# FASE 09 — MÓDULO CAR WASH

## TASK 09.001 — Tipos vehículo

Ejemplo:

```text
CAR
SUV
PICKUP
VAN
MOTORCYCLE
```

- [ ] CRUD.

---

## TASK 09.002 — Servicios lavado

- [ ] Nombre.
- [ ] Categoría.
- [ ] Duración estimada.
- [ ] Precio por tipo vehículo.
- [ ] Comisión opcional.
- [ ] Estado.

---

## TASK 09.003 — Bahías

- [ ] Tabla wash_bays.
- [ ] Código.
- [ ] Estado.
- [ ] Sucursal.

---

## TASK 09.004 — Crear Wash Order

- [ ] Cliente.
- [ ] Vehículo.
- [ ] Servicios.
- [ ] Hora llegada.
- [ ] Estado RECEIVED.
- [ ] Total estimado.

---

## TASK 09.005 — Cola lavado

- [ ] Vista Kanban.
- [ ] RECEIVED.
- [ ] QUEUED.
- [ ] ASSIGNED.
- [ ] WASHING.
- [ ] DETAILING.
- [ ] READY.

---

## TASK 09.006 — Asignar empleado

- [ ] Seleccionar empleado.
- [ ] Registrar hora.
- [ ] Registrar bahía.
- [ ] Cambiar estado.

---

## TASK 09.007 — Finalizar lavado

- [ ] Hora fin.
- [ ] Duración.
- [ ] Estado READY.
- [ ] Calcular comisión.

---

## TASK 09.008 — Cobrar lavado

- [ ] Crear charges.
- [ ] Registrar payment.
- [ ] Afectar caja.
- [ ] Solicitar documento fiscal.
- [ ] Imprimir.

---

## TASK 09.009 — Comisiones

- [ ] Regla por servicio.
- [ ] Regla por empleado.
- [ ] Total.
- [ ] Reporte.

---

## TASK 09.010 — Lavado interno Rent Car

- [ ] Crear orden con source RENTAL.
- [ ] No crear ingreso cliente.
- [ ] Registrar costo operacional.
- [ ] Actualizar vehículo al terminar.

---

# FASE 10 — MÓDULO RENT CAR: FLOTA

## TASK 10.001 — Vehicles

Campos:

```text
code
plate
vin
make
model
year
color
category
mileage
fuel_level
status
daily_rate
weekly_rate
```

- [ ] Migration.
- [ ] Model.
- [ ] CRUD.

---

## TASK 10.002 — Documentos vehículo

- [ ] Seguro.
- [ ] Matrícula.
- [ ] Fecha vencimiento.
- [ ] Archivo.
- [ ] Alertas.

---

## TASK 10.003 — Fotos vehículo

- [ ] Upload.
- [ ] Tipo.
- [ ] Fecha.
- [ ] Relación.

---

## TASK 10.004 — Estado vehículo

- [ ] Enum.
- [ ] State machine.
- [ ] Validar transiciones.
- [ ] Registrar historial.

---

## TASK 10.005 — Tarifas

- [ ] Diaria.
- [ ] Semanal.
- [ ] Mensual opcional.
- [ ] Temporada.
- [ ] Categoría.
- [ ] Overrides autorizados.

---

# FASE 11 — RENT CAR: RESERVAS

## TASK 11.001 — Reservation

- [ ] Cliente.
- [ ] Fecha inicio.
- [ ] Fecha fin.
- [ ] Categoría.
- [ ] Vehículo opcional.
- [ ] Tarifa.
- [ ] Estado.

---

## TASK 11.002 — Disponibilidad

- [ ] Consultar reservas.
- [ ] Consultar rentas.
- [ ] Excluir mantenimiento.
- [ ] Excluir lavado.
- [ ] Evitar doble reserva.

---

## TASK 11.003 — Calendario

- [ ] Vista diaria.
- [ ] Semanal.
- [ ] Mensual.
- [ ] Filtro sucursal.
- [ ] Filtro vehículo.

---

## TASK 11.004 — Confirmar reserva

- [ ] Validar disponibilidad.
- [ ] Guardar precio.
- [ ] Estado CONFIRMED.
- [ ] Auditoría.

---

# FASE 12 — RENT CAR: CONTRATOS

## TASK 12.001 — Crear contrato

- [ ] Desde reserva.
- [ ] Sin reserva.
- [ ] Cliente.
- [ ] Vehículo.
- [ ] Fechas.
- [ ] Tarifas.
- [ ] Políticas.
- [ ] Estado DRAFT.

---

## TASK 12.002 — Depósito

- [ ] Monto.
- [ ] Método.
- [ ] Cuenta.
- [ ] Registrar payment.
- [ ] Registrar liability.
- [ ] No registrar revenue.

---

## TASK 12.003 — Firma cliente

- [ ] Captura firma.
- [ ] Timestamp.
- [ ] IP/device.
- [ ] Documento final.
- [ ] Bloquear cambios sensibles.

---

## TASK 12.004 — Entrega vehículo

- [ ] Kilometraje salida.
- [ ] Combustible salida.
- [ ] Fotos.
- [ ] Daños previos.
- [ ] Firma.
- [ ] Estado RENTED.

---

## TASK 12.005 — Inspección salida

- [ ] Frente.
- [ ] Atrás.
- [ ] Lado izquierdo.
- [ ] Lado derecho.
- [ ] Interior.
- [ ] Odómetro.
- [ ] Combustible.

---

# FASE 13 — RENT CAR: DEVOLUCIÓN

## TASK 13.001 — Registrar devolución

- [ ] Fecha/hora.
- [ ] Kilometraje.
- [ ] Combustible.
- [ ] Fotos.
- [ ] Estado RETURNED.

---

## TASK 13.002 — Inspección devolución

- [ ] Comparar fotos.
- [ ] Registrar daños nuevos.
- [ ] Registrar observaciones.
- [ ] Estado INSPECTION.

---

## TASK 13.003 — Cargo combustible

- [ ] Regla.
- [ ] Cantidad.
- [ ] Precio.
- [ ] Crear charge.

---

## TASK 13.004 — Cargo retraso

- [ ] Calcular retraso.
- [ ] Aplicar tolerancia.
- [ ] Crear charge.

---

## TASK 13.005 — Cargo daño

- [ ] Descripción.
- [ ] Evidencia.
- [ ] Monto.
- [ ] Autorización.
- [ ] Crear charge.

---

## TASK 13.006 — Aplicar depósito

- [ ] Devolver completo.
- [ ] Aplicar parcial.
- [ ] Aplicar total.
- [ ] Generar movimientos contables.
- [ ] Auditoría.

---

## TASK 13.007 — Cerrar contrato

- [ ] Verificar cargos.
- [ ] Verificar pagos.
- [ ] Verificar depósito.
- [ ] Generar fiscal.
- [ ] Estado CLOSED.

---

## TASK 13.008 — Enviar a lavado

- [ ] Vehicle status WASH_PENDING.
- [ ] Emitir domain event.
- [ ] Crear wash order interno.
- [ ] Asociar vehículo.

---

# FASE 14 — MANTENIMIENTO DE FLOTA

## TASK 14.001 — Maintenance Types

- [ ] Aceite.
- [ ] Frenos.
- [ ] Neumáticos.
- [ ] Inspección.
- [ ] Reparación.

---

## TASK 14.002 — Maintenance Schedule

- [ ] Por km.
- [ ] Por fecha.
- [ ] Regla.
- [ ] Próximo mantenimiento.

---

## TASK 14.003 — Maintenance Order

- [ ] Vehículo.
- [ ] Tipo.
- [ ] Taller.
- [ ] Costo.
- [ ] Estado.
- [ ] Evidencia.

---

## TASK 14.004 — Bloqueo disponibilidad

- [ ] Vehículo en mantenimiento no reservable.
- [ ] Tests.

---

# FASE 15 — MOTOR FISCAL

## TASK 15.001 — Fiscal Profile

- [ ] Empresa.
- [ ] RNC.
- [ ] Tipo emisor.
- [ ] Ambiente.
- [ ] Configuración.
- [ ] Estado.

---

## TASK 15.002 — Fiscal Document Types

Preparar:

```text
E31
E32
E33
E34
```

y extensibilidad.

---

## TASK 15.003 — Fiscal Sequences

- [ ] Tabla.
- [ ] Tipo.
- [ ] Secuencia.
- [ ] Bloqueo concurrencia.
- [ ] Auditoría.

---

## TASK 15.004 — Fiscal Documents

- [ ] Source type.
- [ ] Source id.
- [ ] Customer.
- [ ] Totals.
- [ ] Taxes.
- [ ] Status.
- [ ] e-NCF.
- [ ] TrackID.

---

## TASK 15.005 — Fiscal Lines

- [ ] Descripción.
- [ ] Cantidad.
- [ ] Precio.
- [ ] Impuestos.
- [ ] Descuento.

---

## TASK 15.006 — FiscalGateway Interface

Métodos:

```text
issue
validate
sign
submit
status
creditNote
debitNote
```

---

## TASK 15.007 — LegacyNcfGateway

- [ ] Emitir NCF tradicional.
- [ ] Mantener misma interfaz.
- [ ] Tests.

---

## TASK 15.008 — DGII XML Generator

- [ ] Generar estructura.
- [ ] Mapear documento.
- [ ] Tests.

---

## TASK 15.009 — XSD Validation

- [ ] Cargar XSD.
- [ ] Validar.
- [ ] Guardar errores.
- [ ] No enviar XML inválido.

---

## TASK 15.010 — Secure Certificate Storage

- [ ] Certificado cifrado.
- [ ] Secret separado.
- [ ] Permisos.
- [ ] Rotación.
- [ ] Auditoría.

---

## TASK 15.011 — Digital Signature

- [ ] Firmar XML.
- [ ] Verificar firma.
- [ ] Tests.

---

## TASK 15.012 — DGII Authentication

- [ ] Implementar autenticación.
- [ ] Manejar expiración.
- [ ] Manejar errores.
- [ ] Logs seguros.

---

## TASK 15.013 — Submit e-CF

- [ ] Queue fiscal.
- [ ] Enviar.
- [ ] Registrar respuesta.
- [ ] Guardar TrackID.

---

## TASK 15.014 — Consulta estado

- [ ] Job.
- [ ] Consultar TrackID.
- [ ] Actualizar estado.
- [ ] Backoff.

---

## TASK 15.015 — Rechazos

- [ ] Guardar códigos.
- [ ] Mostrar causa.
- [ ] Marcar REJECTED.
- [ ] Crear bandeja administrativa.

---

## TASK 15.016 — Contingencia

- [ ] Detectar indisponibilidad.
- [ ] Marcar CONTINGENCY.
- [ ] Encolar.
- [ ] Reintentar.
- [ ] Evitar duplicados.

---

## TASK 15.017 — Nota de crédito

- [ ] Permiso.
- [ ] Documento referencia.
- [ ] Motivo.
- [ ] Totales.
- [ ] Fiscal.
- [ ] Ledger.

---

## TASK 15.018 — Nota de débito

- [ ] Permiso.
- [ ] Documento referencia.
- [ ] Motivo.
- [ ] Fiscal.
- [ ] Ledger.

---

# FASE 16 — AGENTE LOCAL WINDOWS

## TASK 16.001 — Crear proyecto Kotlin

- [ ] Gradle Kotlin DSL.
- [ ] Ktor.
- [ ] Logging.
- [ ] Config.
- [ ] Tests.

---

## TASK 16.002 — Endpoint health

```text
GET /api/status
```

- [ ] Solo localhost.
- [ ] Respuesta versión.
- [ ] Estado agente.

---

## TASK 16.003 — Seguridad agente

- [ ] Bind 127.0.0.1.
- [ ] Token terminal.
- [ ] Validar Origin.
- [ ] Firmar requests.
- [ ] Rate limiting.
- [ ] Logs.

---

## TASK 16.004 — Listar impresoras

```text
GET /api/printers
```

- [ ] Detectar.
- [ ] Mostrar nombre.
- [ ] Estado.

---

## TASK 16.005 — Test impresora

```text
POST /api/test
```

- [ ] Imprimir texto.
- [ ] Resultado.
- [ ] Manejar error.

---

## TASK 16.006 — Print Ticket

```text
POST /api/print
```

- [ ] Validar payload.
- [ ] ESC/POS.
- [ ] Cortar papel.
- [ ] Resultado.

---

## TASK 16.007 — Abrir gaveta

```text
POST /api/drawer/open
```

- [ ] Requiere autorización.
- [ ] ESC/POS pulse.
- [ ] Resultado.
- [ ] Log local.

---

## TASK 16.008 — Configuración terminal

- [ ] Printer.
- [ ] Drawer.
- [ ] Paper width.
- [ ] Encoding.
- [ ] Terminal ID.

---

## TASK 16.009 — Windows Service

- [ ] Instalar servicio.
- [ ] Auto start.
- [ ] Restart on failure.
- [ ] Uninstall.
- [ ] Logs.

---

## TASK 16.010 — Auto Update

- [ ] Version check.
- [ ] Download firmado.
- [ ] Validar checksum.
- [ ] Actualizar.
- [ ] Rollback.

---

# FASE 17 — INTEGRACIÓN WEB + AGENTE

## TASK 17.001 — Detectar agente

- [ ] Health check.
- [ ] UI connected/disconnected.
- [ ] Retry.

---

## TASK 17.002 — Registrar terminal

- [ ] Terminal ID.
- [ ] Branch.
- [ ] BusinessUnit.
- [ ] CashRegister.
- [ ] Token.

---

## TASK 17.003 — Print Job

- [ ] Server genera payload.
- [ ] Browser envía agente.
- [ ] Agente imprime.
- [ ] Registrar resultado.

---

## TASK 17.004 — Drawer Flow

Solo abrir automáticamente cuando:

```text
payment contains CASH
```

- [ ] Venta confirmada.
- [ ] Pago registrado.
- [ ] Print.
- [ ] Drawer pulse.

---

## TASK 17.005 — Apertura manual

- [ ] Permiso `cash.drawer.open`.
- [ ] Motivo.
- [ ] Auditoría servidor.
- [ ] Ejecutar agente.

---

# FASE 18 — PWA Y OFFLINE

## TASK 18.001 — PWA base

- [ ] Manifest.
- [ ] Service Worker.
- [ ] Installable.
- [ ] Cache assets.

---

## TASK 18.002 — IndexedDB

Stores:

```text
products
prices
customers_cache
pending_sales
pending_payments
print_jobs
sync_queue
```

---

## TASK 18.003 — Cache catálogo Bar

- [ ] Productos.
- [ ] Precios.
- [ ] Categorías.
- [ ] Recetas no necesarias completas.

---

## TASK 18.004 — Venta offline

- [ ] UUID local.
- [ ] Crear sale local.
- [ ] Payment local.
- [ ] Print local.
- [ ] Guardar sync queue.

---

## TASK 18.005 — Sync Engine

- [ ] Detectar conexión.
- [ ] Enviar operaciones.
- [ ] Idempotency key.
- [ ] Resolver respuesta.
- [ ] Marcar sync.

---

## TASK 18.006 — Conflictos

- [ ] Precio cambió.
- [ ] Producto eliminado.
- [ ] Sesión caja cerrada.
- [ ] Duplicado.
- [ ] Resolver política.

---

## TASK 18.007 — Fiscal después de sync

- [ ] Operación sincronizada.
- [ ] Crear fiscal request.
- [ ] Queue fiscal.
- [ ] Respetar contingencia.

---

# FASE 19 — AUDITORÍA

## TASK 19.001 — Audit Log

Campos:

```text
user
ip
device
module
action
entity
entity_id
before
after
reason
timestamp
```

---

## TASK 19.002 — Auditoría automática

Registrar:

- [ ] Login.
- [ ] Cambio precio.
- [ ] Descuento.
- [ ] Anulación.
- [ ] Refund.
- [ ] Cash out.
- [ ] Drawer open.
- [ ] Contract edit.
- [ ] Deposit application.
- [ ] Inventory adjustment.
- [ ] Fiscal changes.

---

## TASK 19.003 — UI auditoría

- [ ] Filtros.
- [ ] Usuario.
- [ ] Fecha.
- [ ] Módulo.
- [ ] Acción.
- [ ] Entidad.

---

# FASE 20 — DASHBOARD ADMIN

## TASK 20.001 — Dashboard Global

KPIs:

- [ ] Ingresos.
- [ ] Gastos.
- [ ] Margen.
- [ ] Cash.
- [ ] Bancos.
- [ ] Cuentas por cobrar.
- [ ] Depósitos custodia.
- [ ] Fiscal pendientes.
- [ ] Cajas abiertas.

---

## TASK 20.002 — Dashboard Bar

- [ ] Ventas.
- [ ] Ticket promedio.
- [ ] Coste.
- [ ] Margen.
- [ ] Top productos.
- [ ] Inventario bajo.
- [ ] Mermas.

---

## TASK 20.003 — Dashboard Wash

- [ ] Vehículos hoy.
- [ ] En cola.
- [ ] En lavado.
- [ ] Tiempo promedio.
- [ ] Ticket promedio.
- [ ] Ingresos.
- [ ] Comisiones.

---

## TASK 20.004 — Dashboard Rent Car

- [ ] Flota total.
- [ ] Disponible.
- [ ] Reservado.
- [ ] Rentado.
- [ ] Lavado.
- [ ] Mantenimiento.
- [ ] Utilización.
- [ ] Ingresos.
- [ ] Depósitos.
- [ ] Rentas vencidas.

---

## TASK 20.005 — Dashboard Fiscal

- [ ] e-CF emitidos.
- [ ] Aceptados.
- [ ] Pendientes.
- [ ] Rechazados.
- [ ] Contingencia.
- [ ] Facturación.

---

# FASE 21 — REPORTES

## TASK 21.001 — Ventas por BusinessUnit

- [ ] Día.
- [ ] Semana.
- [ ] Mes.
- [ ] Año.

---

## TASK 21.002 — Caja

- [ ] Aperturas.
- [ ] Cierres.
- [ ] Diferencias.
- [ ] Movimientos.
- [ ] Cajero.

---

## TASK 21.003 — Inventario

- [ ] Existencias.
- [ ] Valorización.
- [ ] Movimientos.
- [ ] Mermas.
- [ ] Bajo stock.

---

## TASK 21.004 — Rent Car

- [ ] Utilización.
- [ ] Ingreso por vehículo.
- [ ] Mantenimiento.
- [ ] Daños.
- [ ] Clientes.
- [ ] Rentas vencidas.

---

## TASK 21.005 — Lavado

- [ ] Servicios vendidos.
- [ ] Productividad.
- [ ] Empleados.
- [ ] Comisiones.
- [ ] Tiempo promedio.

---

## TASK 21.006 — Fiscal

- [ ] Emitidos.
- [ ] Aceptados.
- [ ] Rechazados.
- [ ] Tipo comprobante.
- [ ] Rango fecha.

---

# FASE 22 — NOTIFICACIONES

## TASK 22.001 — Notification Core

- [ ] Database notifications.
- [ ] Email.
- [ ] Queue.

---

## TASK 22.002 — Alertas Rent Car

- [ ] Reserva próxima.
- [ ] Renta vencida.
- [ ] Seguro próximo.
- [ ] Mantenimiento próximo.

---

## TASK 22.003 — Alertas Inventario

- [ ] Stock mínimo.
- [ ] Producto crítico.

---

## TASK 22.004 — Alertas fiscales

- [ ] Rechazo.
- [ ] Contingencia.
- [ ] Certificado próximo a vencer.

---

# FASE 23 — SEGURIDAD

## TASK 23.001 — Authentication

- [ ] Login.
- [ ] Logout.
- [ ] Reset password.
- [ ] Rate limit.

---

## TASK 23.002 — MFA administrador

- [ ] Activar TOTP.
- [ ] Recovery codes.
- [ ] Enforce para OWNER/ADMIN.

---

## TASK 23.003 — Session Security

- [ ] Timeout.
- [ ] Regeneración.
- [ ] Device tracking.
- [ ] Logout remote.

---

## TASK 23.004 — Secrets

- [ ] No secrets Git.
- [ ] `.env`.
- [ ] Secret manager producción.
- [ ] Rotación.

---

## TASK 23.005 — File Upload Security

- [ ] MIME.
- [ ] Size.
- [ ] Virus scanning opcional.
- [ ] Storage privado.
- [ ] Signed URLs.

---

## TASK 23.006 — API Security

- [ ] Auth.
- [ ] Scope.
- [ ] Rate limits.
- [ ] Validation.
- [ ] Idempotency.

---

# FASE 24 — TESTING

## TASK 24.001 — Unit tests Core

- [ ] Roles.
- [ ] Scopes.
- [ ] Permissions.

---

## TASK 24.002 — Finance tests

- [ ] Cash open.
- [ ] Close.
- [ ] Mixed payments.
- [ ] Refund.
- [ ] Deposit.

---

## TASK 24.003 — Bar tests

- [ ] Sale.
- [ ] Recipe consumption.
- [ ] Void.
- [ ] Inventory.

---

## TASK 24.004 — Wash tests

- [ ] State transitions.
- [ ] Commission.
- [ ] Internal wash.

---

## TASK 24.005 — Rental tests

- [ ] Availability.
- [ ] Reservation conflict.
- [ ] Contract.
- [ ] Return.
- [ ] Deposit.
- [ ] State machine.

---

## TASK 24.006 — Fiscal tests

- [ ] Sequence.
- [ ] XML.
- [ ] XSD.
- [ ] Signature.
- [ ] Gateway mock.
- [ ] Rejection.
- [ ] Retry.
- [ ] Idempotency.

---

## TASK 24.007 — Agent tests

- [ ] Security.
- [ ] Print.
- [ ] Drawer.
- [ ] Config.
- [ ] Error handling.

---

## TASK 24.008 — E2E

Flujos mínimos:

- [ ] Bar cash sale.
- [ ] Bar mixed payment.
- [ ] Wash order.
- [ ] Rent reservation.
- [ ] Rent contract.
- [ ] Rent return.
- [ ] Fiscal issue.
- [ ] Cash close.

---

# FASE 25 — DATOS Y BACKUPS

## TASK 25.001 — Backup MySQL

- [ ] Diario.
- [ ] Cifrado.
- [ ] Retención.
- [ ] Offsite.

---

## TASK 25.002 — Backup files

- [ ] Contracts.
- [ ] Photos.
- [ ] Fiscal XML.
- [ ] Documents.

---

## TASK 25.003 — Restore Test

- [ ] Restaurar DB.
- [ ] Restaurar files.
- [ ] Verificar integridad.
- [ ] Documentar RTO/RPO.

---

# FASE 26 — OBSERVABILIDAD

## TASK 26.001 — Application Logs

- [ ] Structured logging.
- [ ] Request ID.
- [ ] User ID.
- [ ] Module.

---

## TASK 26.002 — Queue Monitoring

- [ ] Failed jobs.
- [ ] Fiscal queue.
- [ ] Notifications.
- [ ] Alerts.

---

## TASK 26.003 — Error Tracking

- [ ] Backend.
- [ ] Frontend.
- [ ] Agent.

---

## TASK 26.004 — Health Checks

- [ ] App.
- [ ] DB.
- [ ] Redis.
- [ ] Queue.
- [ ] Storage.
- [ ] Fiscal gateway.

---

# FASE 27 — DEPLOYMENT

## TASK 27.001 — Staging

- [ ] Linux server.
- [ ] PHP.
- [ ] MySQL.
- [ ] Redis.
- [ ] HTTPS.
- [ ] Queue worker.
- [ ] Scheduler.

---

## TASK 27.002 — Production

- [ ] Linux.
- [ ] Nginx o Apache correctamente endurecido.
- [ ] PHP-FPM.
- [ ] MySQL 8.4 LTS.
- [ ] Redis.
- [ ] SSL.
- [ ] Backups.
- [ ] Firewall.

---

## TASK 27.003 — Deploy script

- [ ] Maintenance.
- [ ] Pull/build.
- [ ] Composer.
- [ ] Frontend build.
- [ ] Migrations.
- [ ] Cache.
- [ ] Queue restart.
- [ ] Health check.

---

## TASK 27.004 — Rollback

- [ ] Código.
- [ ] Migraciones compatibles.
- [ ] Backup.
- [ ] Procedimiento documentado.

---

# FASE 28 — INSTALACIÓN EN NEGOCIO

## TASK 28.001 — Terminal Bar

- [ ] Navegador.
- [ ] PWA.
- [ ] Agent.
- [ ] Printer.
- [ ] Drawer.
- [ ] Scanner.
- [ ] Cash register.

---

## TASK 28.002 — Terminal Lavado

- [ ] Usuario.
- [ ] BusinessUnit scope.
- [ ] PWA.
- [ ] Printer si aplica.

---

## TASK 28.003 — Terminal Rent Car

- [ ] Usuario.
- [ ] Scope.
- [ ] Camera/file upload.
- [ ] Printer.

---

## TASK 28.004 — Admin

- [ ] OWNER.
- [ ] MFA.
- [ ] Dashboard.
- [ ] Reports.

---

# FASE 29 — PILOTO

## TASK 29.001 — Datos iniciales

- [ ] Empresa.
- [ ] Sucursal.
- [ ] Usuarios.
- [ ] Roles.
- [ ] Productos.
- [ ] Servicios.
- [ ] Vehículos.
- [ ] Cajas.
- [ ] Cuentas.

---

## TASK 29.002 — Simulación Bar

- [ ] 20 ventas.
- [ ] Efectivo.
- [ ] Tarjeta.
- [ ] Mixto.
- [ ] Refund.
- [ ] Cierre caja.

---

## TASK 29.003 — Simulación Wash

- [ ] 10 órdenes.
- [ ] Estados.
- [ ] Comisión.
- [ ] Cobro.
- [ ] Lavado interno.

---

## TASK 29.004 — Simulación Rent Car

- [ ] Reserva.
- [ ] Contrato.
- [ ] Depósito.
- [ ] Entrega.
- [ ] Devolución.
- [ ] Cargos.
- [ ] Cierre.

---

## TASK 29.005 — Simulación Fiscal

- [ ] Documento consumo.
- [ ] Crédito fiscal.
- [ ] Rechazo simulado.
- [ ] Reintento.
- [ ] Nota crédito.

---

# FASE 30 — GO LIVE

## TASK 30.001 — Checklist técnico

- [ ] Backup.
- [ ] SSL.
- [ ] Queue.
- [ ] Scheduler.
- [ ] Agent.
- [ ] Printer.
- [ ] Drawer.
- [ ] Roles.
- [ ] Fiscal.
- [ ] Logs.

---

## TASK 30.002 — Checklist operativo

- [ ] Cajeros entrenados.
- [ ] Rent Car entrenado.
- [ ] Lavado entrenado.
- [ ] Administrador entrenado.
- [ ] Procedimiento contingencia.
- [ ] Procedimiento cierre caja.

---

## TASK 30.003 — Activación

- [ ] Congelar datos de prueba.
- [ ] Limpiar entorno productivo.
- [ ] Cargar saldos iniciales.
- [ ] Abrir primera caja.
- [ ] Realizar primera venta.
- [ ] Imprimir.
- [ ] Confirmar dashboard.
- [ ] Confirmar fiscal.

---

# 20. REGLA DE EJECUCIÓN PARA CADA IA

Antes de empezar cualquier TASK:

```text
1. Leer CURRENT_TASK.md.
2. Leer PROJECT_STATUS.md.
3. Leer solo la sección necesaria de ARCHITECTURE.md.
4. No modificar módulos no relacionados.
5. Ejecutar pruebas.
6. Registrar cambios.
7. Actualizar CURRENT_TASK.md.
8. Actualizar PROJECT_STATUS.md.
9. Hacer commit pequeño.
```

---

# 21. FORMATO DE RESULTADO DE CADA TASK

```markdown
## Task Result

Task:
PHASE-XX-TASK-XXX

Status:
DONE

Files Modified:
- ...

Migrations:
- ...

Tests Added:
- ...

Tests Executed:
- ...

Result:
PASS

Notes:
...

Next Task:
PHASE-XX-TASK-XXX
```

---

# 22. REGLA DE COMMITS

Cada tarea debe intentar producir un commit único.

Formato:

```text
feat(bar): add product categories
feat(rental): add vehicle state machine
feat(finance): add cash sessions
fix(fiscal): prevent duplicate sequence allocation
test(wash): add wash order state tests
```

No agrupar múltiples fases en un solo commit.

---

# 23. REGLA DE MIGRACIONES

Cada migration debe:

- Ser reversible.
- Tener índices.
- Tener foreign keys.
- Evitar campos ambiguos.
- Evitar datos calculados innecesarios.
- Mantener integridad referencial.
- Ser compatible con rollback cuando sea seguro.

---

# 24. REGLA DE IDS

Usar:

- ID interno bigint para relaciones eficientes.
- UUID/ULID público cuando el recurso se exponga externamente.

No exponer IDs secuenciales sensibles cuando no sea necesario.

---

# 25. REGLA DE DINERO

Nunca usar FLOAT.

Usar:

```text
DECIMAL
```

Definir escala apropiada.

Ejemplo:

```text
DECIMAL(18,2)
```

---

# 26. REGLA DE IMPUESTOS

No hardcodear ITBIS dentro de controllers.

Crear motor/configuración tributaria.

Guardar:

- Tasa aplicada.
- Base imponible.
- Impuesto calculado.
- Exención.
- Tipo.

---

# 27. REGLA DE TIEMPO

Guardar timestamps backend preferiblemente de forma consistente y convertir para presentación.

Timezone del negocio:

```text
America/Santo_Domingo
```

---

# 28. REGLA DE EVENTOS DE DOMINIO

Eventos iniciales:

```text
BarSaleCompleted
WashOrderCreated
WashStarted
WashCompleted
RentalReserved
RentalStarted
RentalReturned
RentalClosed
VehicleNeedsWash
PaymentRegistered
CashSessionOpened
CashSessionClosed
FiscalDocumentRequested
FiscalDocumentAccepted
FiscalDocumentRejected
InventoryConsumed
```

---

# 29. REGLA DE IDEMPOTENCIA

Obligatoria en:

- Pagos.
- Sincronización offline.
- Fiscal.
- Print jobs críticos.
- Webhooks futuros.

Cada operación crítica debe poder detectarse como duplicada.

---

# 30. REGLA DE VERSIONADO

API:

```text
/api/v1/
```

Agent:

```text
agent_version
protocol_version
```

Fiscal:

```text
fiscal_schema_version
```

---

# 31. FUNCIONES FUTURAS YA PREVISTAS

No implementar en V1 salvo necesidad, pero dejar arquitectura preparada para:

- Membresías de lavado.
- Fidelización.
- Reconocimiento de matrícula.
- RFID.
- Reservas online públicas.
- Portal cliente.
- App Android.
- WhatsApp.
- SMS.
- Pantalla cliente.
- KDS cocina.
- Mesas.
- Multiempresa SaaS.
- Multi-moneda.
- Integración bancaria.
- Integración tarjetas.
- API pública.
- Business Intelligence.

---

# 32. CRITERIOS DE FINALIZACIÓN DEL PROYECTO

El sistema se considera V1 listo cuando:

- [ ] Roles y scopes funcionan.
- [ ] Administrador ve todo.
- [ ] Cajera Bar no accede Rent Car.
- [ ] Rent Car tiene ciclo completo.
- [ ] Lavado tiene flujo completo.
- [ ] Bar tiene POS completo.
- [ ] Inventario descuenta correctamente.
- [ ] Caja abre/cierra correctamente.
- [ ] Pago mixto funciona.
- [ ] Depósitos Rent Car no inflan ingresos.
- [ ] Ledger balancea.
- [ ] Fiscal está desacoplado.
- [ ] e-CF puede integrarse.
- [ ] Agente imprime.
- [ ] Gaveta abre con efectivo.
- [ ] Auditoría registra acciones.
- [ ] POS tolera caída temporal de Internet.
- [ ] Backups funcionan.
- [ ] Tests críticos pasan.
- [ ] Dashboard global muestra información correcta.
- [ ] Producción puede desplegarse de forma reproducible.

---

# 33. ORDEN OBLIGATORIO DE IMPLEMENTACIÓN

No alterar sin registrar decisión en `DECISIONS.md`.

```text
00 Preparación
01 Core organizacional
02 Seguridad
03 Clientes/empleados
04 Finanzas
05 Ledger
06 Inventario
07 Bar
08 POS UX
09 Car Wash
10 Fleet
11 Reservations
12 Rental Contracts
13 Rental Returns
14 Maintenance
15 Fiscal
16 Local Agent
17 Web-Agent Integration
18 Offline
19 Audit
20 Dashboards
21 Reports
22 Notifications
23 Security Hardening
24 Testing
25 Backups
26 Observability
27 Deployment
28 Installation
29 Pilot
30 Go Live
```

---

# 34. ESTRATEGIA PARA IA CON POCO CONTEXTO

Nunca darle el proyecto completo.

Ejemplo:

```text
IA #1
TASK 04.003
Crear cash_registers.

Contexto:
- ARCHITECTURE sección Finance.
- DATABASE sección cash_registers.
- CURRENT_TASK.

Resultado:
Migration + Model + Factory + Tests.
```

Después:

```text
IA #2
TASK 04.004
Crear cash_sessions.
```

Cada IA continúa leyendo los documentos de estado.

Esto permite utilizar:

- Modelos locales.
- Modelos pequeños.
- Diferentes AIs.
- Agentes especializados.

sin que necesiten cargar toda la aplicación en contexto.

---

# 35. FIN DEL PLAN MAESTRO

Este archivo debe considerarse la fuente principal del orden de desarrollo.

Si durante la implementación se descubre una mejor decisión:

1. No modificar silenciosamente la arquitectura.
2. Registrar la propuesta.
3. Actualizar `DECISIONS.md`.
4. Actualizar `ARCHITECTURE.md`.
5. Actualizar este plan si cambia el orden.
6. Continuar después de validar que no rompe otros dominios.
