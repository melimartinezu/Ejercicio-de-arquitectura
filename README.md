# Ejemplo de Diseño de Arquitectura

Ejemplo de diseño de arquitectura basado en Attribute-Driven Design (ADD).

## Proceso

![](docs/img/add-v3.0.png)

1. Revisar las entradas al proceso, es decir, los requerimientos arquitecturalmente significativos (ASR) o *drivers* de arquitectura: el propósito, la funcionalidad principal, los atributos de calidad, las preocupaciones de arquitectura y las restricciones.
2. Establecer un objetivo para la iteración, seleccionando unos ASR claves para abordar en la iteración.
3. Seleccionar uno o más elementos de la arquitectura para refinar. En la priemra iteración normalmente implica el sistema como un solo elemento que debe ser descompuesto.
4. Seleccionar uno o más conceptos de diseño, tales como arquitecturas de referencia, patrones de diseño, tácticas, librerías de terceros, frameworks y componentes que proveen soluciones a los ASR seleccionados.
5. Instanciar (incluir) los elementos seleccionados en el diseño estableciendo responsabilidades e interfaces, y conectando los elementos entre sí.
6. Elaborar vistas de arquitectura y registrar decisiones de diseño.
7. Analizar si se ha logrado el objetivo de la iteración. Si no se ha logrado, se debe volver al paso 2.

Se deben realizar nuevas iteraciones hasta que se hallan planteado diseños que cumplan con los ASR de la solución.


## Trabajo relacionadao

Este repositorio está basado en ideas y código del artículo [An LLM-assisted approach to designing software
architectures using ADD](https://arxiv.org/pdf/2506.22688).

- Cervantes, Humberto; Kazman, Rick and Cao. Yuanfang[An LLM-assisted approach to designing software
architectures using ADD](https://arxiv.org/pdf/2506.22688). arXiv. Junio 2025.
- Repositorios de ejemplo
    - [HotelPricing](https://github.com/otrebmuh/HotelPricingSystem)
    - [EventTicket](https://github.com/otrebmuh/EventTicketSystem)


## Referencias

- [Attribute-Driven Design (ADD)](https://en.wikipedia.org/wiki/Attribute-Driven_Design). Wikipedia.
- [ADD 3.0: Rethinking Drivers and Decisions in the Design Process](https://www.sei.cmu.edu/library/add-30-rethinking-drivers-and-decisions-in-the-design-process/). Software Engineering Institute, Carnegie Mellon University. 2015