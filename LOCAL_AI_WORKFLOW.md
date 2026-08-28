# LOCAL_AI_WORKFLOW.md

## Protocolo de trabajo para IA local con contexto reducido

**Objetivo:** permitir que una IA local programe proyectos grandes sin cargar el repositorio completo en contexto.

> La IA no debe intentar recordar todo el proyecto. Debe localizar, cargar, modificar y validar únicamente el contexto necesario para la tarea actual.

---

# 1. Flujo obligatorio

```text
Tarea actual
   ↓
Leer estado del proyecto
   ↓
Buscar arquitectura relevante
   ↓
Consultar Graphify / Repo Map
   ↓
Consultar Git si hace falta contexto histórico
   ↓
Seleccionar archivos mínimos
   ↓
Leer código relevante
   ↓
Implementar
   ↓
Ejecutar pruebas
   ↓
Actualizar documentación
   ↓
Commit pequeño
```

---

# 2. Antes de programar

Leer, si existen:

```text
CURRENT_TASK.md
PROJECT_STATUS.md
DECISIONS.md
docs/ARCHITECTURE.md
```

No cargar documentos completos si son muy grandes. Buscar solamente la sección relevante.

---

# 3. CURRENT_TASK.md manda

Si existe `CURRENT_TASK.md`, trabajar únicamente esa tarea.

Formato recomendado:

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

## Tests
...

## Result
PENDING
```

No avanzar a otra tarea por iniciativa propia.

---

# 4. Primera opción: Graphify

Si Graphify está disponible, usarlo antes de abrir muchos archivos.

Buscar:

```text
Entidad principal
Clase
Servicio
Controller
Evento
Listener
Job
Policy
Test
Migration
```

Ejemplo:

```text
Task:
Cerrar sesión de caja.

Buscar:
CashSession
CashRegister
CashMovement
CloseCashSession
CashSessionClosed
```

Obtener cuando sea posible:

```text
Definición
Referencias
Imports
Callers
Callees
Interfaces
Implementaciones
Eventos
Listeners
Tests
```

Construir un mapa mínimo:

```text
CashSession
├── belongsTo CashRegister
├── hasMany CashMovement
├── used by CloseCashSession
├── emits CashSessionClosed
└── tested by CashSessionTest
```

Después abrir solo los archivos necesarios.

---

# 5. Si Graphify no basta

Usar búsqueda del repositorio:

```text
rg
git grep
grep
find
IDE search
```

Preferir `rg`.

Ejemplos:

```bash
rg "CashSession" .
rg "RentalReturned" app tests
rg "cash.drawer.open" .
git grep "FiscalGateway"
```

---

# 6. Git como memoria del proyecto

Usar Git para entender:

- por qué existe una implementación;
- qué cambió;
- cuándo cambió;
- cómo era antes;
- qué archivos suelen cambiar juntos;
- si una regresión fue introducida recientemente.

Comandos útiles:

```bash
git status
git log --oneline -20
git log -- path/to/file
git log --all --grep="cash"
git show <commit>
git blame path/to/file
git grep "FiscalGateway"
```

Siempre ejecutar primero:

```bash
git status
```

No sobrescribir trabajo pendiente de otro agente.

---

# 7. Git destructivo prohibido

No ejecutar sin autorización explícita:

```bash
git reset --hard
git clean -fd
git checkout -- .
git restore .
git push --force
```

No borrar cambios existentes solo porque no pertenecen a la tarea.

---

# 8. Selección de contexto

Después de Graphify/Git, construir un conjunto mínimo.

Objetivo normal:

```text
5–20 archivos relevantes
```

No cargar:

```text
todo app/
todo vendor/
todo node_modules/
todo el repositorio
```

---

# 9. Presupuesto para modelos de 64K

Usar aproximadamente:

```text
Current Task                  1K–3K
Project Status                1K–3K
Arquitectura relevante       2K–5K
Repo Map / Graphify          2K–5K
Código relevante            20K–35K
Tests / errores              5K–10K
Reserva para respuesta      10K–20K
```

No llenar el contexto al 100%.

---

# 10. Archivos grandes

Si un archivo es muy grande, no cargarlo completo automáticamente.

Primero obtener:

```text
imports
clase
métodos
propiedades
firmas
líneas relevantes
```

Luego leer:

```text
método afectado
helpers llamados
interfaces relacionadas
tests relacionados
```

---

# 11. Flujo para bugs

```text
Error
 ↓
Stack trace
 ↓
Archivo origen
 ↓
Símbolo afectado
 ↓
Graphify
 ↓
Dependencias directas
 ↓
Test relacionado
 ↓
Corrección
 ↓
Test
```

Nunca:

```text
Bug
 ↓
Leer proyecto completo
```

---

# 12. Flujo para nueva funcionalidad

Ejemplo:

```text
Implementar devolución de vehículo
```

Buscar primero:

```text
RentalContract
RentalReturn
Vehicle
VehicleInspection
Deposit
Payment
```

Después:

```text
leer interfaces
↓
leer modelos
↓
leer servicios
↓
leer tests
↓
implementar
```

No cargar Bar, Fiscal o Inventario salvo que realmente participen.

---

# 13. Cambios entre módulos

Ejemplo:

```text
Al devolver vehículo crear lavado interno.
```

Contexto mínimo:

```text
RentalReturn
Vehicle
Domain Events
VehicleNeedsWash
WashOrder
Listener
Tests
```

Preferir:

```text
RentalReturned
      ↓
VehicleNeedsWash
      ↓
WashOrderCreated
```

Evitar acoplamiento directo innecesario.

---

# 14. Respetar límites de módulo

Arquitectura esperada:

```text
Core
Finance
Fiscal
Bar
CarWash
Rental
Inventory
Reporting
Audit
Shared
```

Una tarea en un módulo no debe modificar otros salvo necesidad demostrable.

Si debe hacerlo:

1. identificar la dependencia;
2. explicar por qué;
3. revisar arquitectura;
4. modificar lo mínimo.

---

# 15. No inventar duplicados

Antes de crear:

```text
Service
Repository
DTO
Event
Enum
Helper
```

buscar si ya existe.

Orden:

```text
Graphify
↓
rg / git grep
↓
crear solo si no existe
```

Evitar duplicados como:

```text
PaymentService
PaymentsService
PaymentManager
ProcessPaymentService
```

para la misma responsabilidad.

---

# 16. Reutilizar patrones existentes

Antes de crear un nuevo:

```text
Controller
Service
Action
Policy
Job
Event
Test
```

buscar uno equivalente dentro del proyecto y seguir:

- estructura;
- nombres;
- validación;
- errores;
- logging;
- testing.

---

# 17. Modelo de datos

Antes de crear/modificar tablas buscar:

```text
Migration
Model
Relations
Indexes
Foreign Keys
Enums
Queries
```

No crear columnas duplicadas.

Nunca usar `FLOAT` para dinero.

Usar `DECIMAL` según convención del proyecto.

---

# 18. Seguridad

Antes de crear endpoints revisar:

```text
Authentication
Permissions
Policies
Scopes
Validation
Rate limiting
Audit
```

Ocultar un botón en frontend no sustituye autorización backend.

---

# 19. Reglas financieras

Mantener siempre:

```text
Venta ≠ Pago
Pago ≠ Cash Movement
Caja ≠ Cuenta financiera
Depósito ≠ Ingreso
Factura ≠ Pago
```

---

# 20. Regla fiscal

No colocar lógica fiscal directamente dentro de:

```text
Bar
CarWash
Rental
```

Usar interfaces/eventos:

```text
CommercialOperationCompleted
        ↓
FiscalDocumentRequested
        ↓
Fiscal Engine
```

---

# 21. Implementación

Una vez localizado el contexto:

1. definir el cambio mínimo;
2. modificar archivos;
3. evitar refactors no relacionados;
4. ejecutar formatter;
5. ejecutar prueba específica;
6. ejecutar pruebas relacionadas;
7. revisar diff.

---

# 22. Pruebas

Primero ejecutar la prueba más específica.

Ejemplo:

```bash
php artisan test --filter=CashSessionTest
```

Después:

```text
tests del módulo
```

Y si el cambio es crítico:

```text
suite completa
```

Frontend:

```text
typecheck
lint
unit tests
build
```

No eliminar ni comentar tests para obtener PASS.

---

# 23. Si una prueba falla

```text
Leer error
↓
Identificar causa
↓
Buscar símbolo
↓
Revisar diff
↓
Corregir
↓
Ejecutar nuevamente
```

No corregir por prueba y error sin entender la causa.

---

# 24. Revisar diff

Antes de terminar:

```bash
git diff
```

Buscar:

- archivos inesperados;
- cambios accidentales;
- código debug;
- secrets;
- console logs;
- comentarios temporales;
- formateo masivo no relacionado.

---

# 25. Actualizar estado

Al completar:

```text
CURRENT_TASK.md
PROJECT_STATUS.md
CHANGELOG_AI.md
```

Si hubo una decisión arquitectónica:

```text
DECISIONS.md
```

---

# 26. Formato de resultado

```markdown
## Task Result

Task:
PHASE-XX-TASK-XXX

Status:
DONE

Files Modified:
- ...

Files Created:
- ...

Tests Added:
- ...

Tests Executed:
- ...

Result:
PASS

Architecture Changes:
None

Notes:
...

Next Task:
PHASE-XX-TASK-XXX
```

---

# 27. PROJECT_STATUS.md

Mantenerlo breve.

```markdown
# Project Status

## Current Phase
04 - Finance

## Completed
- Cash Registers
- Cash Sessions
- Cash Movements

## Current
- Cash Session Close

## Blocked
None

## Next
- Mixed Payments
```

---

# 28. CHANGELOG_AI.md

Registrar solo información útil para el siguiente agente.

```markdown
## 2026-08-27 — TASK 04.007

Implemented cash session closing.

Files:
- CloseCashSession.php
- CashSessionController.php
- CashSessionTest.php

Important:
Closed sessions reject new cash movements.
```

---

# 29. DECISIONS.md

Guardar decisiones duraderas.

```markdown
## DECISION-014 — Rental Deposits

Rental security deposits are liabilities and never rental revenue.

Implementation:
Finance/CustomerDeposits

Reason:
Deposits remain refundable until applied.
```

---

# 30. Commits pequeños

Una tarea debe intentar producir un commit pequeño.

Ejemplos:

```text
feat(finance): add cash session closing
feat(rental): add return inspection
fix(fiscal): prevent duplicate e-NCF allocation
test(wash): cover wash state transitions
```

No mezclar múltiples funcionalidades.

---

# 31. Si existen cambios ajenos

Si `git status` muestra modificaciones no relacionadas:

```text
NO BORRAR
NO RESET
NO SOBRESCRIBIR
```

Trabajar alrededor de ellas.

Si impiden la tarea, registrar el bloqueo.

---

# 32. Manager Agent

Si existe un manager:

```text
Manager
  ↓
lee CURRENT_TASK
  ↓
consulta Graphify
  ↓
consulta Git
  ↓
selecciona contexto
  ↓
entrega archivos al Coding Model
```

El coding model debe recibir:

```text
Task
Relevant architecture
Repo map
Relevant files
Tests
```

No el proyecto completo.

---

# 33. Handoff al Coding Model

```markdown
# Coding Task

Task:
TASK 04.007

Goal:
Implement cash session close.

Architecture:
Finance module owns CashSession.

Relevant Symbols:
- CashSession
- CashMovement
- CashRegister
- CloseCashSession

Relevant Files:
- app/Finance/...
- tests/Finance/...

Rules:
- Closed session cannot receive movements.
- Expected cash must be calculated.
- Difference must be stored.
- Audit required.

Do Not Modify:
- Rental
- Bar
- Fiscal

Tests:
- normal close
- positive difference
- negative difference
- already closed
```

---

# 34. Cuándo consultar Git

Usar Git cuando:

- una implementación parece extraña;
- hay una regresión;
- falta contexto arquitectónico;
- una función cambió recientemente;
- se necesita saber comportamiento anterior;
- existen cambios no documentados.

No consultar historial para cada línea.

---

# 35. Cuándo consultar Graphify

Usar Graphify para:

- símbolos desconocidos;
- dependencias;
- relaciones;
- llamadas;
- eventos;
- rutas de ejecución;
- impacto de cambios;
- tests relacionados.

Graphify debe ser la primera opción estructural.

---

# 36. Cuándo usar búsqueda textual

Usar `rg` / `git grep` cuando:

- Graphify no encuentra algo;
- se busca configuración;
- permiso;
- string;
- endpoint;
- variable de entorno;
- nombre de tabla.

---

# 37. Antes de crear un archivo

Comprobar:

```text
¿Ya existe?
¿Existe equivalente?
¿Pertenece a este módulo?
¿Está permitido por la arquitectura?
¿Es realmente necesario?
```

---

# 38. Cambio mínimo

Preferir:

```text
3 archivos correctos
```

sobre:

```text
30 archivos refactorizados
```

si la tarea no requiere el refactor.

---

# 39. No hacer limpieza fuera de alcance

No cambiar innecesariamente:

- nombres;
- estilos;
- imports;
- carpetas;
- estructura;
- formato.

---

# 40. Control de tokens

Si el contexto crece:

1. conservar CURRENT_TASK;
2. conservar reglas críticas;
3. conservar mapa de dependencias;
4. resumir archivos ya entendidos;
5. sacar código no relacionado;
6. volver a consultar archivos cuando sea necesario.

La memoria del proyecto vive fuera del contexto.

---

# 41. Resumir archivos ya entendidos

Ejemplo:

```text
CashSession:
- belongs to CashRegister
- state OPEN/CLOSED
- stores opening_amount
- stores closing totals
```

Después se puede retirar el archivo completo del contexto.

---

# 42. Si una tarea supera el contexto

Dividirla.

Ejemplo:

```text
Implementar módulo de devolución
```

convertir en:

```text
13.001 Return model
13.002 Return service
13.003 Inspection
13.004 Charges
13.005 Deposit application
13.006 Close contract
```

Nunca forzar una tarea gigante dentro de 64K.

---

# 43. Criterios de DONE

Una tarea solo está terminada si:

- [ ] objetivo implementado;
- [ ] arquitectura respetada;
- [ ] permisos respetados;
- [ ] pruebas pasan;
- [ ] lint/typecheck relevantes pasan;
- [ ] diff revisado;
- [ ] documentación actualizada;
- [ ] estado actualizado;
- [ ] no se modificó código fuera de alcance sin justificación.

---

# 44. Regla final

Comportarse como un desarrollador senior trabajando en un repositorio grande:

```text
Buscar
↓
Entender
↓
Reducir contexto
↓
Modificar
↓
Probar
↓
Documentar
↓
Continuar
```

Nunca:

```text
Leer todo
↓
Adivinar
↓
Modificar muchas cosas
↓
Esperar que funcione
```

La memoria real del proyecto vive en:

```text
Git
Graphify
Documentación
Tests
Código
```

No dentro del contexto temporal del modelo.
