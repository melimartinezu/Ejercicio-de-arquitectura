---
applyTo: '**'
---
## Conversación

- Siempre conteste en el chat en español aunque se hagan preguntas en otro idioma.
- Siempre escriba la docuementación en español.
- Siempre escriba el código en inglés.

## Estructura del repositorio

La documentación de la arquitectura está en la carpeta `docs/`

- `docs/0-overview/`
  - `attribute-driven-design.md` — Guía del proceso ADD (Attribute-Driven Design) usado en este proyecto.

- `docs/1-drivers/` — Requisitos y drivers de arquitectura.
  - `1-descripcion.md` — Caso de negocio y descripción general del sistema (contexto, casos de uso, escenarios QA, prioridades).
  - `2-req-funcionales.md` — Requisitos funcionales (casos de uso y notas). 
  - `3-atributos-calidad.md` — Atributos de calidad (QA) con escenarios y métricas propuestas.
  - `4-preocupaciones.md` — Preocupaciones arquitectónicas iniciales (CRN-*).
  - `5-restricciones.md` — Restricciones (CON-*) incluyendo ahora preferencias tecnológicas y proveedor cloud.

- `docs/2-proceso-diseño/` — Documentos de las iteraciones del proceso ADD.
  - `plan-diseño.md` — Plan de iteraciones y prioridad de drivers.
  - `iteracion-${numero-iteración}.md` — Documento de cada una de las iteraciones de diseño.

- `docs/3-vistas-arquitectura/` — Vistas arquitectónicas (diagramas C4, PlantUML y archivos relacionados).
  - `architectura.md` — Documento de arquitectura principal con secciones (contexto, drivers, modelo de dominio, 

- `docs/4-adr/` — Architectural Decision Records (ADRs).
