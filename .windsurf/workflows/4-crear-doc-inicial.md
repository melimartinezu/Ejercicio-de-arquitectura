---
description: Crear el esqueleto de la documentación de arquitectura
auto_execution_mode: 1
---

Cree un esqueleto del documento de arquitectura en la carpeta `docs/3-vistas-arquitectura`. La estructura del documento es la siguiente e incluye instrucciones sobre lo que debe incluir en esta versión inicial:

1.- Introducción
Cree una descripción del documento

2.- Diagrama de contexto
Incluya el diagrama de contexto descritos en `docs/1-drivers`. Incluya un párrafo al principio que describa lo que muestra este diagrama.

3.- Drivers de Arquitectura
Incluya un resumen de los drivers descritos en `docs/1-drivers`, incluyendo sus prioridades. Debe separar las historias de usuario, los escenarios de atributos de calidad, las preocupaciones y las restricciones en tablas separadas.

4.- Modelo de dominio
Incluya el modelo de dominio que creó en `docs/5-dominio`

5.- Diagrama de contenedores
Esta sección contiene el diagrama principal de contenedores, según el enfoque C4.
Los contenedores incluyen aplicaciones de alto nivel o almacenes de datos que se ejecutan dentro de su sistema, incluyendo frontends, bases de datos, colas de mensajes, aplicaciones web y microservicios. Cree un diagrama vacío e incluya un párrafo al principio que describa qué es.

Esta sección también debe incluir una tabla con el nombre del contenedor y sus responsabilidades.

6.- Diagramas de componentes
Incluya solo un párrafo que explique que, para cada contenedor de la sección anterior que desarrollaremos, incluiremos una subsección con un diagrama de componentes que detallará el diseño interno del contenedor. Cada diagrama de componentes debe tener una tabla asociada con el nombre de los componentes y sus responsabilidades.

No incluya nada más en el documento por ahora.

7.- Diagramas de secuencia
Crearemos un diagrama de secuencia para cada caso de uso o escenario de atributo de calidad.
Cree una subsección para cada uno de los drivers que corresponden con casos de uso y escenarios de atributos de calidad que se mencionan en @IterationPlan.md.
Incluya diagramas de secuencia vacíos por el momento.

8.- Interfaces
Esta sección incluirá detalles sobre los contratos; deje esta sección en blanco por el momento. 

9.- Decisiones de diseño
Esta sección describe las decisiones de diseño relevantes que dieron lugar a este diseño.

Esta sección solo debe incluir una tabla vacía con las columnas "impulsor", "decisión", "justificación" y "alternativa descartada".