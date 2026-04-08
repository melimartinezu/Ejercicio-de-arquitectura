## Caso de Negocio

AD&D Hotels es una cadena de hoteles de negocios de tamaño mediano (actualmente alrededor de 300 hoteles) que ha experimentado un crecimiento robusto en los últimos años. La infraestructura de TI de la compañía está compuesta por muchas aplicaciones diferentes como un Sistema de Gestión de Propiedades, un Sistema de Análisis Comercial, un Sistema de Reservas Empresarial, un Sistema de Gestión de Canales y, en el centro de este sistema de sistemas, está el Sistema de Precios Hoteleros, como se ve en el siguiente diagrama de contexto:

```mermaid
flowchart TD
    subgraph System
        EndUser[Usuario Final] -->|Envía cambios de precios| HPS
        HPS -->|Precios| PropertyManagementSystem[Sistema de Gestión de Propiedades]
        HPS -->|Precios| ChannelManagementSystem[Sistema de Gestión de Canales]
        HPS -->|Precios| CommercialAnalysisSystem[Sistema de Análisis Comercial]
        HPS -->|Credenciales de usuario| UserIdentityService[Servicio de Identidad de Usuario]
        HPS -->|Precios| OtherSystems[Otros Sistemas]
    end
```  
Diagrama de contexto para el Sistema de Precios Hoteleros


El Sistema de Precios Hoteleros (HPS) es utilizado por gerentes de ventas y representantes comerciales para establecer precios de habitaciones en fechas específicas para los diferentes hoteles de la compañía. Los precios están asociados con diferentes tarifas (por ejemplo, una tarifa pública o una tarifa con descuento) y la mayoría de los precios para las diferentes tarifas se calculan tomando una tarifa base y aplicándole reglas de negocio (aunque algunas de las tarifas también pueden ser fijas y no depender de la tarifa base). Los gerentes típicamente cambian los precios de las tarifas base y fijas, y usando esta información, el Sistema de Precios Hoteleros calcula los precios de todas las tarifas para todas las habitaciones en todos los hoteles, los cuales también varían según los tipos de habitaciones disponibles en cada hotel. Los precios que son calculados por el HPS son utilizados por otros sistemas en la compañía para hacer reservas y también son enviados a diferentes agencias de viajes en línea a través del Sistema de Gestión de Canales (CMS). Los sistemas de la compañía están alojados con un proveedor de nube que ofrece un servicio de identidad de usuario que gestiona usuarios y proporciona funcionalidades de Inicio de Sesión Único.

AD&D Hotels quiere modernizar su infraestructura de TI, siendo el primer paso el reemplazo completo del sistema de precios existente que fue desarrollado hace varios años y está sufriendo problemas de confiabilidad, rendimiento, disponibilidad y mantenibilidad, y esto ha resultado en pérdidas financieras. Además, la compañía ha experimentado dificultades porque muchos de sus sistemas están conectados usando endpoints tradicionales de solicitud-respuesta SOAP y REST: los cambios en una aplicación frecuentemente impactan otras aplicaciones y complican el despliegue de actualizaciones individuales a aplicaciones específicas. Además, la falla de una aplicación particular puede propagarse a través de todo el sistema. Adicionalmente, algunas de las aplicaciones interactúan usando lo que ahora son anti-patrones bien conocidos como la integración a través de una base de datos compartida. Los principios de Arquitectura Empresarial recientemente revisados dentro de la organización están mandando una migración del sistema hacia un modelo más desacoplado.  

Como parte del esfuerzo de modernización, AD&D hotels también quiere integrar prácticas Ágiles (específicamente Scrum) y DevOps en el desarrollo del Sistema de Precios Hoteleros. Los artefactos en el proceso de desarrollo se mueven a través de cuatro ambientes diferentes:

-   Desarrollo: Este es un ambiente local en las computadoras de los desarrolladores
-   Integración: Este es un ambiente en la nube donde se prueba una versión integrada del HPS. En este ambiente, el sistema no está conectado con todos los sistemas externos y por lo tanto algunos de estos sistemas externos son sustituidos por mocks.
-   Staging: Este es un ambiente en la nube donde se realizan las pruebas finales del sistema (incluyendo pruebas de carga) antes del despliegue. Aquí el sistema está conectado a versiones de prueba de todos los sistemas externos. Al final de un sprint, el sistema típicamente se demuestra desde este ambiente.
 -   Producción: Este es el ambiente de ejecución del mundo real.   

##  Requisitos del Sistema

Se habían realizado previamente actividades de elicitación de requisitos, y lo siguiente es un resumen de los requisitos más importantes recopilados.

### Funcionalidad principal

La funcionalidad del Sistema de Precios Hoteleros es conceptualmente simple; las principales historias de usuario para el sistema se muestran usando un diagrama de Casos de Uso en la Figura 8.2.

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Usuario\n(Comercial/Administrador)" as Usuario
actor "Sistema Externo" as SistemaExterno

rectangle "Sistema de Precios Hoteleros" {
  usecase "HPS-1:\nIniciar Sesión" as UC1
  usecase "HPS-2:\nCambiar Precios" as UC2
  usecase "HPS-3:\nConsultar Precios" as UC3
  usecase "HPS-4:\nGestionar Hoteles" as UC4
  usecase "HPS-5:\nGestionar Tarifas" as UC5
  usecase "HPS-6:\nGestionar Usuarios" as UC6
}

Usuario --> UC1
Usuario --> UC2
Usuario --> UC3
Usuario --> UC4
Usuario --> UC5
Usuario --> UC6
SistemaExterno --> UC3

@enduml
```

Diagrama de Casos de Uso inicial para el Sistema de Precios Hoteleros

Cada uno de estos casos de uso se describe en la siguiente tabla:

|Caso de uso  |Descripción  |
|--|--|
|HPS-1: Iniciar Sesión  |Un usuario (comercial o administrador) proporciona sus credenciales en una ventana de inicio de sesión. El sistema verifica estas credenciales contra un servicio de identidad de usuario y, si tiene éxito, proporciona acceso al sistema. Una vez que ha iniciado sesión, un usuario solo puede hacer consultas y cambios a los hoteles para los cuales ha sido autorizado. |
|HPS-2: Cambiar Precios|Un usuario selecciona un hotel específico para el cual está autorizado a cambiar precios y selecciona fechas particulares donde quiere hacer cambios de precios ya sea a una tarifa base o una tarifa fija. Todos los precios para las tarifas que se calculan desde la tarifa base se calculan en ese punto. El sistema permite que los cambios de precios sean simulados antes de que sean realmente cambiados. Cuando los precios son cambiados, son enviados al Sistema de Gestión de Canales y quedan disponibles para consulta por sistemas externos.|
|HPS-3: Consultar Precios|Un usuario o un sistema externo consulta precios para un hotel dado a través de la interfaz de usuario o una API de consulta.|
|HPS-4: Gestionar Hoteles|Un administrador agrega, cambia o modifica información de hoteles. Esto incluye editar las tasas de impuestos del hotel, tarifas disponibles y tipos de habitaciones.|
|HPS-5: Gestionar Tarifas|Un administrador agrega, cambia o modifica tarifas. Esto incluye definir las reglas de negocio de cálculo para las diferentes tarifas.|
|HPS-6: Gestionar Usuarios|Un administrador cambia permisos para un usuario dado.|
 

### Escenarios de atributos de calidad

Además de los casos de uso anteriores, se elicitaron y documentaron varios escenarios de atributos de calidad. Los siete más relevantes e importantes se presentan en la siguiente tabla. Para cada escenario también identificamos la historia de usuario con la que está asociado.


| ID  | Atributo de Calidad  | Escenario  | Historia de usuario asociada  |
|---|---|---|---|
|QA-1|Rendimiento|Se cambia un precio de tarifa base para un hotel y fecha específicos durante operación normal, los precios para todas las tarifas y tipos de habitaciones para el hotel son publicados (listos para consulta) en menos de 100 ms.|HPS-2|
|QA-2|Confiabilidad|Un usuario realiza múltiples cambios de precios en un hotel dado. El 100% de los cambios de precios son publicados (disponibles para consulta) exitosamente y también son recibidos por el sistema de gestión de canales.|HPS-2|
|QA-3|Disponibilidad|El SLA de tiempo de actividad de consultas de precios debe ser del 99.9% fuera de las ventanas de mantenimiento.|Todos|
|QA-4|Escalabilidad|El sistema soportará inicialmente un mínimo de 100,000 consultas de precios por día a través de su API y debería ser capaz de manejar hasta 1,000,000 sin disminuir la latencia promedio en más del 20%.|HPS-3|
|QA-5|Seguridad|Un usuario inicia sesión en el sistema a través del front-end. Las credenciales del usuario son validadas contra el Servicio de Identidad de Usuario y, una vez que ha iniciado sesión, se le presentan solo las funciones que está autorizado a usar.|Todos|
|QA-6|Modificabilidad|Se agrega al sistema soporte para un endpoint de consulta de precios con un protocolo diferente a REST (ej. gRPC). El nuevo endpoint no requiere que se hagan cambios a los componentes centrales del sistema.|Todos|
|QA-9|Testeabilidad|El 100% del sistema y sus elementos deben soportar pruebas de integración independientemente de los sistemas externos|Todos|
|QA-7|Desplegabilidad|La aplicación se mueve entre ambientes no productivos como parte del proceso de desarrollo. No se necesitan cambios en el código.|Todos|
|QA-8|Monitoreabilidad|Un operador del sistema desea medir el rendimiento y confiabilidad de la publicación de precios durante la operación. El sistema proporciona un mecanismo que permite que el 100% de estas medidas sean recolectadas según sea necesario.|HPS-2|

### Restricciones

Finalmente, se recopiló un conjunto de restricciones sobre el sistema y su implementación. Estas se presentan en la siguiente tabla.

| ID  | Restricción  |
|---|---|
|CON-1|Los usuarios deben interactuar con el sistema a través de un navegador web en diferentes plataformas Windows, OSX y Linux, y diferentes dispositivos.|
|CON-2|Gestionar usuarios a través del servicio de identidad del proveedor de nube y alojar recursos en la nube.|
|CON-3|El código debe estar alojado en una plataforma propietaria basada en Git que ya está en uso por otros proyectos en la compañía|
|CON-4|El lanzamiento inicial del sistema debe ser entregado en 6 meses, pero una versión inicial del sistema (MVP) debe ser demostrada a los interesados internos en como máximo 2 meses.|
|CON-5|El sistema debe interactuar inicialmente con los sistemas existentes a través de APIs REST pero puede necesitar soportar otros protocolos más adelante.|
|CON-6|Se debe favorecer un enfoque nativo de la nube al diseñar el sistema.|


### Preocupaciones arquitectónicas

Dado que este es un desarrollo greenfield, solo se identificaron inicialmente algunas preocupaciones generales y estas se muestran en la siguiente tabla.

| ID  | Preocupación  |
|---|---|
|CRN-1|Establecer una estructura inicial general del sistema.|
|CRN-2|Aprovechar el conocimiento del equipo sobre tecnologías Java y el framework Angular.|
|CRN-3|Asignar trabajo a los miembros del equipo de desarrollo.|
|CRN-4|Evitar introducir deuda técnica|
|CRN-5|Configurar una infraestructura de despliegue continuo.|

##  Prioridades

Se determinó que las historias de usuario principales son:

* HPS-2: Cambiar Precios \- Porque soporta directamente el negocio principal  
* HPS-3: Consultar Precios \- Porque soporta directamente el negocio principal  
* HPS-4: Gestionar Hoteles \- Porque establece una base para muchas otras historias de usuario

Los escenarios para el HPS han sido priorizados de la siguiente manera:

| ID del Escenario | Importancia para el cliente | Dificultad de implementación según el arquitecto |
| :---- | :---- | :---- |
| QA-1 \- Rendimiento | Alta | Alta |
| QA-2 \- Confiabilidad | Alta | Alta |
| QA-3 \- Disponibilidad | Alta | Alta |
| QA-4 \- Escalabilidad  | Alta | Alta |
| QA-5 \- Seguridad | Alta | Media |
| QA-6 \- Modificabilidad | Media | Media |
| QA-7 \- Desplegabilidad | Media | Media |
| QA-8 \- Monitoreabilidad | Media | Media |
| QA-9 \- Testeabilidad | Media | Media |

De esta lista, QA-1, QA-2, QA-3, QA-4 y QA-5 son seleccionados como drivers primarios.
