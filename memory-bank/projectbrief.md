# TrackFlow — Project Brief

## 1. Contexto de negocio

TrackFlow es una empresa de logística de última milla y gestión de almacenes fundada en 2009 en Los Ángeles, Estados Unidos.

Opera en Estados Unidos y España, con almacenes en Los Ángeles y Zaragoza. Cuenta con aproximadamente 130 empleados y una facturación anual cercana a los 9 millones de euros.

Ofrece servicios de almacenamiento, preparación de pedidos, distribución mediante transportistas y gestión de devoluciones para marcas de comercio electrónico.

La fuente oficial de información empresarial es el archivo `BRIEFING.md`, ubicado en la raíz del monorepo.

## 2. Situación actual

TrackFlow tiene una operación logística consolidada, pero enfrenta importantes limitaciones tecnológicas:

- Los almacenes utilizan sistemas diferentes y carecen de visibilidad global del inventario.
- La gestión de transportistas y el seguimiento de paquetes requieren numerosas tareas manuales.
- Las devoluciones se aprueban o rechazan individualmente mediante revisión humana.
- La atención al cliente depende de respuestas manuales y fuentes de información dispersas.
- La arquitectura tecnológica combina sistemas heredados e integraciones poco documentadas.
- Los informes empresariales se elaboran manualmente y presentan información desactualizada.

Estas limitaciones dificultan la eficiencia operativa y el crecimiento de la empresa.

## 3. Objetivo de TrackFlow Tech

TrackFlow Tech es la unidad responsable de modernizar la infraestructura tecnológica de la empresa mediante aplicaciones, APIs, integraciones, automatización, ingeniería de datos e inteligencia artificial.

El desarrollo debe respetar los procesos reales y las restricciones descritas en `BRIEFING.md`.

## 4. Área prioritaria del proyecto

El proyecto elegido se centra en el departamento de **Logística Inversa**, dirigido por Sofía Ramos.

Actualmente, las devoluciones representan entre el 18 % y el 25 % del volumen de operaciones, según el cliente y el país.

El equipo realiza manualmente las decisiones de aprobación, recogida, reacondicionamiento y descarte de productos.

El objetivo futuro es desarrollar una solución asistida por inteligencia artificial que ayude a gestionar este proceso de manera más eficiente, consistente y verificable.

## 5. Funcionalidades previstas del proyecto

Como dirección de producto, se contemplan las siguientes capacidades:

- Recibir y organizar solicitudes de devolución.
- Consultar las políticas y condiciones aplicables a cada cliente.
- Evaluar solicitudes mediante reglas configurables.
- Identificar casos que requieren revisión humana.
- Facilitar la coordinación de recogidas con transportistas.
- Registrar el estado y el historial de cada devolución.
- Incorporar posteriormente análisis de imágenes para asistir en la clasificación del estado de los productos.
- Proporcionar información útil para analizar los motivos y patrones de devolución.

Estas funcionalidades son objetivos de desarrollo, no características que ya estén implementadas.

## 6. Principios y restricciones

- No inventar políticas de devolución ni condiciones comerciales que no estén documentadas.
- Mantener trazabilidad de las decisiones y operaciones.
- Diferenciar las automatizaciones propuestas de las funcionalidades realmente implementadas.
- Respetar los datos y procesos descritos en el briefing oficial.
- No asumir integraciones externas, tecnologías ni credenciales sin verificar su disponibilidad.
- Escalar a revisión humana los casos que no puedan resolverse con reglas confiables.
- Respetar la estructura existente del monorepo y las instrucciones de cada directorio.

## 7. Alcance actual del Milestone 1

El primer milestone, **Ingeniería impulsada por IA**, no requiere desarrollar todavía el sistema de devoluciones.

Su objetivo es preparar una infraestructura de trabajo para agentes de programación mediante:

- Un briefing empresarial oficial.
- Un banco de memoria con contexto de negocio, contexto técnico y progreso.
- Un archivo `AGENTS.md` con instrucciones generales y flujo de trabajo.
- Reglas de desarrollo con alcance explícito dentro de `.agents/`.
- Al menos una skill de ingeniería reutilizable y verificable.

## 8. Resultado esperado

Disponer de un monorepo cuyo contexto y reglas permitan a un agente de programación comprender TrackFlow, respetar su arquitectura y colaborar en futuras funcionalidades sin introducir decisiones de negocio inventadas ni cambios fuera de alcance.

Los siguientes milestones ampliarán el proyecto de forma progresiva, según las instrucciones de 4Geeks Academy.