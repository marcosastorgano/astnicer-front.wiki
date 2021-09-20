# Introducción
A lo largo de los años he ido comprobando como crece mi necesidad de tener organizados documentos como facturas, garantías, documentos relativos a impuestos, así como una gestión mas eficiente de mis propios recursos y tiempos. Astorganicer nace como un sistema autónomo para cubrir estas necesidades.

Para poder hacer crecer el sistema de manera paulatina, iremos añadiendo módulos.


## Listado de módulos

1. [Módulo de alta de Localizaciones](Localizaciones) 
2. [Módulo de Usuarios](Usuarios) 

## Arquitectura

Partiremos de un objeto básico denominado **Item** que nos servirá para modelar cualquier elemento de la arquitectura y en el que añadiremos operaciones globales
Todos los **Item** van a tener un nombre, una descripción y podrán tener asociada una localización **Location**.

Tanto **Item** es una abstracción  para agrupar propiedades comunes.

Los objetos finales serán **QR**, **Expendable**, **Location**, **Element**, **Bill** y **Warranty**.

### Ejemplos prácticos de cada objeto final
#### QR
Etiqueta QR que podremos asociar a cualquier **Item**
#### Expendable
Pensado para lo que llamaríamos fungibles. Su gestión no se contempla en etapas tempranas ya que requiere una forma de poder añadir los elementos de forma sencilla y rápida. Ejemplo: Un bote de detergente, un  paquete de bombillas, una silla, ...
#### Location
Pensado como contenedor de cualquier **Item**, incluido otro **Location**
Ejemplo: Chalet, jardín, habitación, armario, cajón...
#### Element
Pensado para objetos con entidad, como una lavadora, una televisión. Se puede asociar una **Warranty** y una **Bill**
#### Bill
Factura
#### Warranty
Garantía

### Diagrama de objetos básico
![Diagrama de objetos](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://github.com/marcosastorgano/astnicer-front/wiki/dia_obj.iuml)

