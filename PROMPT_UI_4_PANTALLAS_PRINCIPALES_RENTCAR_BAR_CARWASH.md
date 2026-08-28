# PROMPT INICIAL UI/UX — PANTALLAS PRINCIPALES

## Rol

Actúa como **Senior UI/UX Designer y Frontend Architect** especializado en sistemas ERP, POS, Rent Car y Car Wash.

Diseña únicamente las **4 pantallas principales iniciales** de una plataforma empresarial que integra:

- Rent Car.
- Car Wash.
- Bar / POS.
- Inventario.
- Cajas.
- Finanzas.
- Facturación electrónica.
- Clientes.
- Empleados.
- Reportes.
- Administración.

El sistema será desarrollado con:

```text
Laravel
PHP
Vue 3
TypeScript
Inertia
Tailwind CSS
MySQL
```

El diseño debe ser moderno, profesional, limpio, rápido y orientado a operación real.

---

# 1. REGLAS GENERALES

- No usar apariencia de plantilla administrativa genérica.
- Mantener una identidad visual consistente en todo el sistema.
- Diseñar primero para desktop.
- Adaptar correctamente a tablet.
- Preparar responsive móvil para administración.
- Usar componentes reutilizables.
- Usar iconografía consistente.
- Utilizar badges claros para estados.
- No depender únicamente del color.
- Evitar exceso de tarjetas, sombras y gradientes.
- Priorizar información operacional y financiera.
- El sidebar debe ser colapsable.
- El topbar debe mostrar sucursal, unidad de negocio, usuario y estados importantes.
- Los menús visibles deben depender de los permisos del usuario.

---

# 2. MENÚ COMPLETO DEL SISTEMA

El diseño debe incluir el sidebar completo con estos nombres.

**IMPORTANTE:** por ahora solo diseñar la navegación y mostrar los nombres.  
No crear las pantallas correspondientes a estos menús excepto las 4 indicadas posteriormente.

```text
Dashboard

OPERACIONES
- Bar / POS
- Car Wash
- Rent Car

COMERCIAL
- Clientes
- Ventas
- Cobros

INVENTARIO
- Inventario
- Almacenes
- Movimientos
- Compras
- Proveedores
- Conteo físico

FINANZAS
- Cajas
- Cuentas
- Movimientos
- Transferencias
- Gastos
- Conciliaciones
- Contabilidad

FISCAL
- Facturación
- e-CF
- Documentos fiscales
- Notas de crédito
- Notas de débito
- Documentos rechazados
- Configuración fiscal

PERSONAL
- Empleados
- Usuarios
- Roles
- Permisos

ANÁLISIS
- Reportes
- Auditoría

SISTEMA
- Sucursales
- Unidades de negocio
- Terminales
- Impresoras
- Configuración
```

---

# 3. TOPBAR GLOBAL

Incluir:

```text
Menú

Sucursal
[ Principal ▼ ]

Área
[ Global / Bar / Car Wash / Rent Car ▼ ]

Búsqueda global

Estado del sistema

Notificaciones

Usuario
```

Mostrar discretamente estados como:

```text
Caja abierta
POS Agent conectado
Impresora disponible
Fiscal operativo
```

---

# 4. PANTALLA 1 — DASHBOARD GENERAL ADMINISTRADOR

Esta será la pantalla principal del propietario o administrador.

Debe responder rápidamente:

> ¿Cómo está funcionando el negocio en este momento?

## Encabezado

Mostrar:

```text
Dashboard

Resumen del negocio

[ Hoy ▼ ]
[ Todas las sucursales ▼ ]
```

## KPIs principales

Diseñar indicadores para:

```text
Ingresos
Gastos
Margen
Flujo de efectivo
```

Cada KPI debe mostrar:

- valor;
- variación;
- tendencia.

## KPIs financieros secundarios

Mostrar:

```text
Efectivo en cajas
Bancos
Cuentas por cobrar
Depósitos en custodia
Cajas abiertas
```

Los depósitos de garantía de Rent Car deben aparecer separados de los ingresos.

## Ingresos por unidad

Mostrar comparación:

```text
Rent Car
Bar
Car Wash
```

## Gráfica principal

Mostrar:

```text
Ingresos vs Gastos
```

con selector:

```text
Día
Semana
Mes
Año
```

## Resumen Rent Car

Mostrar:

```text
Flota total
Disponibles
Rentados
Reservados
Lavado
Mantenimiento
Utilización
```

## Resumen Car Wash

Mostrar:

```text
Vehículos hoy
En cola
En proceso
Listos
Tiempo promedio
Ingresos
```

## Resumen Bar

Mostrar:

```text
Ventas
Tickets
Ticket promedio
Margen
Producto más vendido
Inventario crítico
```

## Cajas abiertas

Ejemplo:

```text
BAR-01
María
RD$34,800

WASH-01
José
RD$22,300

RENT-01
Ana
RD$51,400
```

## Alertas

Mostrar únicamente elementos que requieren atención:

```text
e-CF rechazados
Renta vencida
Mantenimiento vencido
Inventario crítico
Diferencia de caja
```

## Actividad reciente

Ejemplo:

```text
10:42 Venta BAR-1045 registrada
10:37 Toyota Corolla devuelto
10:34 Lavado W-185 terminado
10:26 Caja BAR-02 abierta
```

---

# 5. PANTALLA 2 — POS BAR

Esta pantalla debe ser completamente orientada a venta rápida y pantalla táctil.

NO utilizar el mismo layout visual del dashboard administrativo.

## Layout recomendado

```text
┌────────────────────────────────────────────────────────────┐
│ BAR POS                     Caja BAR-01 ● ABIERTA          │
├────────────┬────────────────────────────┬──────────────────┤
│ Categorías │ Productos                  │ Orden            │
│            │                            │                  │
│ Bebidas    │ [Producto] [Producto]      │ Producto x2      │
│ Comidas    │ [Producto] [Producto]      │ Producto x1      │
│ Tragos     │ [Producto] [Producto]      │                  │
│ Snacks     │                            │ TOTAL            │
│            │                            │ RD$1,850         │
│            │                            │                  │
│            │                            │ [ COBRAR ]       │
└────────────┴────────────────────────────┴──────────────────┘
```

## Debe incluir

- Categorías.
- Productos.
- Búsqueda.
- Código de barras.
- Favoritos.
- Carrito.
- Cantidades.
- Eliminar item.
- Cliente.
- Descuento según permisos.
- Total grande.
- Botón Cobrar prominente.

## Modal de cobro

Mostrar:

```text
Total
RD$1,850
```

Métodos:

```text
EFECTIVO
TARJETA
TRANSFERENCIA
MIXTO
```

Si efectivo:

```text
Recibido
RD$2,000

Cambio
RD$150
```

Botón:

```text
CONFIRMAR COBRO
```

## Hardware

Mostrar discretamente:

```text
Agente ●
Impresora ●
Gaveta ●
```

Si falla la impresora, no perder la venta.

---

# 6. PANTALLA 3 — CAR WASH OPERACIÓN

Debe ser una pantalla operacional optimizada para desktop y tablet.

No debe parecer una tabla administrativa.

## Encabezado

```text
Car Wash

Operación de hoy

[ + NUEVA ORDEN ]
```

## KPIs rápidos

```text
Vehículos hoy
En cola
Lavando
Detallado
Listos
Tiempo promedio
```

## Flujo tipo Kanban

Diseñar columnas:

```text
EN COLA

ASIGNADO

LAVANDO

DETALLADO

LISTO
```

Cada vehículo debe aparecer como tarjeta.

Ejemplo:

```text
Honda Civic
A123456

Lavado Premium

Carlos Martínez

Esperando:
8 min

[Asignar]
```

## Bahías

Mostrar estado de las bahías:

```text
Bahía 1
Honda Civic
Lavando
12 min

Bahía 2
Disponible

Bahía 3
Toyota RAV4
Detallado
26 min
```

## Información importante

Cada orden puede mostrar:

- vehículo;
- placa;
- cliente;
- servicio;
- empleado;
- bahía;
- tiempo;
- estado;
- total.

Los cambios de estado deben respetar la máquina de estados del sistema.

---

# 7. PANTALLA 4 — RENT CAR CONTROL DE FLOTA

Esta será la pantalla principal operacional de Rent Car.

Debe permitir saber inmediatamente:

- qué vehículos están disponibles;
- cuáles están rentados;
- cuáles están reservados;
- cuáles regresan hoy;
- cuáles requieren atención.

## Encabezado

```text
Rent Car

Control de flota
```

Acciones rápidas:

```text
+ Nueva reserva

+ Nuevo contrato

Entregar vehículo

Recibir vehículo
```

## KPIs

Mostrar:

```text
Flota total
Disponibles
Rentados
Reservados
Lavado
Mantenimiento
Utilización
```

## Estado de flota

Visualización:

```text
Disponible
Rentado
Reservado
Lavado
Mantenimiento
```

## Próximas operaciones

Crear dos listas:

```text
ENTREGAS DE HOY
```

y:

```text
DEVOLUCIONES DE HOY
```

Ejemplo:

```text
10:30
Toyota Corolla
Carlos Martínez
ENTREGA

12:00
Hyundai Tucson
Pedro Ruiz
DEVOLUCIÓN
```

## Vehículos que requieren atención

Mostrar:

```text
Renta vencida
Mantenimiento
Seguro próximo a vencer
Daño pendiente
Lavado pendiente
```

## Vista de vehículos

Permitir:

```text
[ Tarjetas ] [ Tabla ]
```

Tarjeta ejemplo:

```text
Toyota Corolla 2024

A123456

DISPONIBLE

45,230 km

Combustible
7/8

RD$3,500/día

[Ver vehículo]
```

---

# 8. SISTEMA DE ESTADOS

Usar badges consistentes.

Ejemplos:

```text
Disponible
Rentado
Reservado
Lavando
Listo
Pagado
Pendiente
Aceptado
Rechazado
Mantenimiento
```

Cada estado debe incluir:

- texto;
- color semántico;
- icono cuando sea útil.

---

# 9. COMPONENTES REUTILIZABLES

Crear como mínimo:

```text
AppSidebar
AppTopbar
ContextSwitcher
KpiCard
TrendCard
ChartCard
StatusBadge
AlertCard
DataTable
VehicleCard
WashOrderCard
CashStatus
AgentStatus
QuickActions
ActivityFeed
```

---

# 10. DATOS DE DEMOSTRACIÓN

Utilizar datos realistas de República Dominicana.

Moneda:

```text
RD$
```

Ejemplos:

```text
Toyota Corolla 2024
Hyundai Tucson 2023
Honda Civic 2022

RD$3,500/día

Lavado Premium
RD$750

Presidente
RD$150
```

Evitar:

```text
Lorem ipsum
John Doe
Product 1
USD
```

---

# 11. RESULTADO A GENERAR

Generar únicamente estas 4 pantallas:

```text
1. Dashboard General Administrador
2. POS Bar
3. Car Wash Operación
4. Rent Car Control de Flota
```

También diseñar:

```text
Sidebar completo
Topbar global
```

El sidebar debe contener **todos los nombres de menús definidos en este documento**, pero:

> NO crear todavía las demás pantallas.

La intención es utilizar estas 4 vistas para definir:

- identidad visual;
- sistema de diseño;
- navegación;
- componentes;
- patrones UX;

y posteriormente continuar desarrollando el resto de las pantallas del sistema siguiendo exactamente el mismo diseño.

---

# 12. CRITERIOS DE CALIDAD

Antes de finalizar validar:

- ¿El administrador entiende el estado del negocio rápidamente?
- ¿La cajera puede vender y cobrar con pocos clics?
- ¿El operador de lavado identifica inmediatamente qué vehículo sigue?
- ¿El agente Rent Car identifica disponibilidad y operaciones de hoy?
- ¿El sidebar contiene todo el sistema sin sentirse saturado?
- ¿Existe una jerarquía visual clara?
- ¿Funciona correctamente en desktop y tablet?
- ¿Los estados son fáciles de comprender?
- ¿El diseño parece un producto empresarial moderno y no una plantilla genérica?

Si alguna respuesta es NO, mejorar el diseño antes de finalizar.
