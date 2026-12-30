---
name: review-trackflow-change
description: Revisa cambios del monorepo TrackFlow antes de un commit para verificar su alcance, coherencia documental y calidad.
---

# Skill — Review TrackFlow Change

## Objetivo

Revisar un conjunto de cambios del monorepo TrackFlow y determinar si cumple las instrucciones del proyecto antes de solicitar autorización para realizar un commit.

Esta skill únicamente analiza y reporta. No modifica archivos.

## Cuándo utilizarla

Cuando una tarea de desarrollo o documentación esté terminada y sea necesario comprobar sus resultados antes del commit.

## Entradas requeridas

1. Descripción de la tarea o milestone.
2. Archivos modificados y cambios propuestos.
3. Criterios de aceptación aplicables.

## Contexto obligatorio

Consultar:

- `BRIEFING.md`
- `AGENTS.md`
- `memory-bank/projectbrief.md`
- `memory-bank/techContext.md`
- `memory-bank/progress.md`
- `.agents/rules/trackflow-development.md`
- Los README de las carpetas afectadas.

## Procedimiento

1. Identificar los archivos añadidos, modificados y eliminados mediante Git.
2. Comparar los cambios con el objetivo y los criterios de aceptación de la tarea.
3. Comprobar que respetan las restricciones de `AGENTS.md` y la estructura del monorepo.
4. Verificar que no introducen datos empresariales inventados, dependencias injustificadas ni modificaciones fuera del alcance.
5. Ejecutar las comprobaciones aplicables o explicar cuáles no pueden ejecutarse.
6. Preparar un informe para revisión humana.

## Salida esperada

Entregar un informe Markdown con:

- Archivos revisados.
- Requisitos cumplidos.
- Errores o incumplimientos detectados.
- Pruebas ejecutadas y resultados.
- Riesgos y aspectos no verificados.
- Veredicto: `APTO`, `REQUIERE CORRECCIONES` o `NO VERIFICADO`.

## Criterios de aceptación

La skill se considera ejecutada correctamente cuando:

1. Todos los archivos modificados han sido identificados.
2. Cada criterio de aceptación de la tarea tiene un resultado explícito.
3. No se declaran pruebas exitosas que no se hayan ejecutado.
4. Cualquier incumplimiento señala el archivo afectado y explica el problema.
5. El informe diferencia errores confirmados de riesgos o verificaciones pendientes.
6. No se modifica ningún archivo ni se realiza commit, push o merge.

## Restricciones

- No inventar resultados de pruebas.
- No modificar `BRIEFING.md` ni otros archivos.
- No instalar dependencias.
- No aprobar automáticamente cambios que no se hayan podido verificar.
- No realizar operaciones de Git que alteren el historial sin autorización.

La decisión final corresponde siempre al desarrollador.