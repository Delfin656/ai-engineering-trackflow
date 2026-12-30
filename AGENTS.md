# TrackFlow — Agent Development Instructions

## 1. Propósito

Este archivo establece las instrucciones obligatorias para los agentes de programación que colaboren en el monorepo de TrackFlow.

El objetivo es mantener un desarrollo coherente, verificable y alineado con los requisitos empresariales de 4Geeks Academy.

## 2. Contexto obligatorio

Al iniciar cada sesión de trabajo, el agente debe consultar:

1. `BRIEFING.md` — fuente oficial de información empresarial.
2. `memory-bank/projectbrief.md` — contexto de negocio y objetivos.
3. `memory-bank/techContext.md` — arquitectura y restricciones técnicas.
4. `memory-bank/progress.md` — estado actual y próximos pasos.
5. `company-choice.md` — orientación del proyecto seleccionado.
6. Los README correspondientes a las carpetas involucradas.
7. `.agents/rules/trackflow-development.md` — regla general de desarrollo, siempre activa.

`BRIEFING.md` es la fuente oficial de información empresarial de TrackFlow. Si `CONTEXT.md`, `CONTEXT.es.md` o los README contradicen sus datos, informa la discrepancia y utiliza el briefing oficial sin inventar información. Si el propio briefing contiene contradicciones, comunícalas y no elijas una versión sin confirmación.

Para la ubicación futura de aplicaciones, respeta `uis/website/`, `uis/backoffice/` y `services/`, según el enunciado del milestone.

## 3. Flujo obligatorio antes de cada commit

El agente debe seguir estos pasos en orden:

1. **Comprender:** leer el contexto, los requisitos y los criterios de aceptación.
2. **Inspeccionar:** revisar los archivos existentes, la rama de trabajo y los cambios pendientes.
3. **Planificar:** explicar qué archivos modificará, por qué y cómo verificará los resultados.
4. **Implementar:** realizar únicamente los cambios aprobados, respetando la arquitectura existente.
5. **Validar:** ejecutar las verificaciones aplicables y comprobar los criterios de aceptación. Informar cualquier prueba que no pueda ejecutarse.
6. **Solicitar revisión:** presentar los cambios, resultados y riesgos. No realizar commit ni push sin autorización explícita del desarrollador.

No se permite omitir pasos ni declarar pruebas exitosas sin ejecutarlas.

## 4. Estructura del monorepo

Respetar las carpetas establecidas por la plantilla:

- `uis/website/` — sitio web público.
- `uis/backoffice/` — aplicación interna.
- `services/` — APIs y servicios backend.
- `agents/` — agentes de IA del producto.
- `skills/` — capacidades de agentes del producto.
- `.agents/rules/` — reglas para agentes de programación.
- `.agents/skills/` — skills para agentes de programación.
- `memory-bank/` — contexto persistente del proyecto.

Antes de crear una carpeta, comprobar que no exista ya una ubicación prevista para esa funcionalidad.

## 5. Restricciones

- No modificar `BRIEFING.md` ni `company-choice.md` sin autorización explícita.
- No alterar configuraciones críticas, datos existentes ni componentes compartidos sin aprobación.
- No introducir frameworks o dependencias sin justificar su necesidad.
- No inventar políticas de devolución, integraciones, APIs ni credenciales.
- No asumir que los sistemas empresariales descritos en el briefing están implementados.
- No incorporar datos sensibles reales en pruebas o ejemplos.
- No modificar archivos fuera del alcance solicitado.
- No realizar commits, push, merges ni Pull Requests sin autorización.

Cuando falten datos esenciales, informar de la incertidumbre y solicitar una decisión antes de continuar.

## 6. Calidad y criterios de aceptación

Cada cambio debe:

- Cumplir los requisitos de su milestone.
- Mantener coherencia con `BRIEFING.md` y los README.
- Incluir verificaciones adecuadas a su naturaleza.
- Evitar cambios innecesarios o funcionalidades no solicitadas.
- Documentar las decisiones técnicas relevantes.

Antes de dar una tarea por terminada, el agente debe indicar los archivos modificados, las verificaciones realizadas, los resultados y los problemas pendientes.

## 7. Mantenimiento del banco de memoria

Al finalizar un milestone o un cambio significativo, actualizar `memory-bank/progress.md` para reflejar el estado real del proyecto.

Actualizar `memory-bank/techContext.md` únicamente cuando se confirmen nuevas decisiones técnicas o cambios de arquitectura.

El banco de memoria debe permanecer alineado con el estado del repositorio.
