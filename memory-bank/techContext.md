# TrackFlow — Technical Context

## 1. Propósito

Este documento describe la estructura técnica, las herramientas disponibles, las restricciones y las decisiones pendientes del monorepo de TrackFlow.

La fuente oficial del contexto empresarial es `BRIEFING.md`. El objetivo del proyecto seleccionado se encuentra en `company-choice.md` y `memory-bank/projectbrief.md`.

## 2. Estado actual del proyecto

TrackFlow parte del monorepo proporcionado por 4Geeks Academy.

Actualmente existe una estructura de carpetas y documentación, pero todavía no hay aplicaciones de TrackFlow ejecutables, una API de devoluciones ni integraciones reales con transportistas.

El Milestone 1 se centra en preparar el banco de memoria, las reglas y las skills para agentes de programación, antes de desarrollar funcionalidades de producto.

## 3. Estructura del monorepo

| Carpeta | Responsabilidad |
|---|---|
| `uis/` | Aplicaciones frontend |
| `services/` | APIs, backend y workers |
| `data/` | Datos, pipelines y evaluaciones |
| `agents/` | Agentes de IA del producto |
| `skills/` | Capacidades de agentes del producto |
| `mcps/` | Servidores y herramientas MCP |
| `workflows/` | Automatizaciones |
| `packages/` | Librerías reutilizables |
| `shared/` | Recursos compartidos |
| `infra/` | Infraestructura y despliegue |
| `scripts/` | Scripts auxiliares |
| `internal/` | Herramientas internas |
| `docs/` | Documentación técnica |

Antes de trabajar en cualquier carpeta, se deben revisar sus instrucciones README.

## 4. Ubicación de futuras aplicaciones

La plantilla establece las siguientes rutas:

- `uis/website/`: sitio web público de TrackFlow.
- `uis/backoffice/`: aplicación interna de administración y operaciones.
- `services/`: APIs y servicios backend.

Estas aplicaciones todavía no están implementadas.

La plantilla recomienda una API FastAPI centralizada y organizada por dominios, pero esa arquitectura aún no está desarrollada.

No se deben crear aplicaciones en rutas paralelas.

## 5. Tecnologías identificadas

**TypeScript:** existe un paquete de tipos compartidos `@repo/shared-types`. La inspección estática confirmó que `packages/shared/package.json` declara `index.ts` en la raíz del paquete, mientras que el archivo existente está en `packages/shared/types/index.ts`. No se ha probado su ejecución.

**Python:** existe un ejemplo de procesamiento de datos con pandas. No constituye una API funcional.

**GitHub Codespaces:** el repositorio incluye una configuración de devcontainer con herramientas y puertos previstos.

**GitHub Copilot:** se utiliza como asistente de programación. Su comportamiento se documentará mediante `AGENTS.md`, `.agents/rules/` y `.agents/skills/`.

No se ha confirmado un framework frontend, base de datos, proveedor de IA ni infraestructura de producción definitiva.

### Contradicciones documentales conocidas

- `BRIEFING.md` identifica al CEO como Thomas Harry y también como Thomas Espinoza; no se ha confirmado cuál es correcto.
- `CONTEXT.md` también menciona a Daniel Espinoza como CEO, y `CONTEXT.es.md` sitúa TrackFlow en México y España, en lugar de Estados Unidos y España como indica el briefing.
- Los README antiguos de `packages/` y `shared/` hacen referencia a `apps/`, pero las aplicaciones se ubicarán en `uis/website/` y `uis/backoffice/`, y el backend en `services/`, según el enunciado del milestone.

Se deben comunicar estas discrepancias y usar `BRIEFING.md` como fuente oficial empresarial, sin resolver mediante suposiciones sus contradicciones internas.

## 6. Restricciones técnicas

- Respetar la estructura y los README del monorepo.
- No inventar APIs, integraciones, credenciales ni tecnologías implementadas.
- No asumir que los sistemas empresariales descritos en el briefing están conectados al repositorio.
- No inventar políticas de devolución ni decisiones comerciales.
- Utilizar datos sintéticos o anonimizados en las pruebas cuando corresponda.
- Documentar las decisiones de arquitectura y los cambios relevantes.
- Solicitar autorización antes de modificar archivos críticos o realizar cambios fuera del alcance.
- Mantener separados los agentes de programación de los agentes de IA del producto.

## 7. Arquitectura empresarial existente

Según `BRIEFING.md`, la empresa opera con dos sistemas de almacén diferentes, un ERP heredado, integraciones Python poco documentadas y bases de datos distribuidas entre proveedores cloud.

Estos son sistemas del escenario empresarial, no componentes ya implementados en este monorepo académico.

## 8. Decisiones pendientes

Quedan por definir o verificar:

- Framework de frontend y base de datos.
- Arquitectura definitiva de APIs.
- Autenticación y permisos.
- Modelos y proveedores de IA.
- Integraciones con transportistas.
- Testing, CI/CD y despliegue.
- Compatibilidad del paquete de tipos compartidos.

Estas decisiones se abordarán según los requisitos de futuros milestones.

## 9. Mantenimiento

Este documento deberá actualizarse cuando se incorporen tecnologías, se implementen componentes o se tomen decisiones técnicas.

Toda modificación debe mantenerse coherente con `BRIEFING.md`, los README del repositorio y las instrucciones generales de `AGENTS.md`.
