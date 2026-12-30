# TrackFlow — Development Rule

## Alcance

**Siempre activa:** esta regla debe aplicarse a cualquier tarea de desarrollo o modificación de archivos dentro del monorepo TrackFlow.

## Objetivo

Garantizar que los cambios sean coherentes con el contexto empresarial, la arquitectura y las restricciones del proyecto.

## Reglas obligatorias

1. Leer `AGENTS.md`, `BRIEFING.md` y los documentos de `memory-bank/` antes de comenzar.
2. Inspeccionar los archivos existentes y consultar los README correspondientes.
3. Respetar las rutas del monorepo:
   - `uis/website/`: sitio público.
   - `uis/backoffice/`: aplicación interna.
   - `services/`: APIs y backend.
4. No crear carpetas paralelas para funcionalidades que ya tienen una ubicación definida.
5. No inventar políticas de devolución, integraciones, tecnologías ni decisiones empresariales.
6. No modificar el briefing oficial ni archivos críticos sin autorización explícita.
7. No introducir dependencias o funcionalidades fuera del alcance solicitado.
8. Ejecutar las verificaciones aplicables y comunicar sus resultados.
9. No realizar commits, push ni merges sin aprobación del desarrollador.

## Criterios de aceptación

La regla se considera respetada cuando:

- Los archivos modificados pertenecen al alcance de la tarea.
- La estructura del monorepo se mantiene.
- Los cambios son coherentes con `BRIEFING.md`.
- No se introducen decisiones técnicas o empresariales inventadas.
- Se informa de las verificaciones realizadas y de cualquier problema pendiente.