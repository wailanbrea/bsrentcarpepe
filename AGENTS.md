# Instrucciones del Proyecto

`LOCAL_AI_WORKFLOW.md` es el protocolo canónico para los agentes locales de
este repositorio. Debe aplicarse en toda tarea de programación, corrección,
revisión o cambio de arquitectura.

## Flujo obligatorio

1. Antes de programar, leer `CURRENT_TASK.md`, `PROJECT_STATUS.md`,
   `DECISIONS.md` y la sección relevante de `docs/ARCHITECTURE.md`, si existen.
2. Si existe `CURRENT_TASK.md`, trabajar únicamente la tarea definida allí y
   respetar sus archivos permitidos y prohibidos.
3. Consultar Graphify o el Repo Map antes de abrir muchos archivos. Usar `rg`
   para búsquedas textuales y Git sólo si se necesita contexto histórico.
4. Seleccionar y leer el contexto mínimo necesario; no cargar el repositorio,
   dependencias ni documentos grandes completos.
5. Antes de crear una clase, servicio, DTO, evento, enum, helper o archivo,
   buscar si ya existe un equivalente y reutilizar los patrones del proyecto.
6. Respetar los límites de módulo y realizar el cambio mínimo necesario.
7. Ejecutar primero las pruebas más específicas, después las relacionadas;
   revisar `git diff` y actualizar el estado o la documentación aplicable.

## Uso del Protocolo

No cargar `LOCAL_AI_WORKFLOW.md` completo de forma predeterminada. Consultar
sólo las secciones pertinentes para la tarea actual, incluidas sus reglas de
seguridad, datos, fiscalidad, pruebas, documentación y criterios de terminado.
