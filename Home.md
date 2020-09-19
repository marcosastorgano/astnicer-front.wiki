# Introducción
A lo largo de los años he ido comprobando como crece mi necesidad de tener organizados documentos como facturas, garantías, documentos relativos a impuestos, así como una gestión mas eficiente de mis propios recursos y tiempos. Astorganicer nace como un sistema autónomo para cubrir estas necesidades.

Para poder hacer crecer el sistema de manera paulatina, iremos añadiendo módulos.


## Listado de módulos

1. [Módulo de alta de Localizaciones](Localizaciones.md) 
2. [Módulo de Usuarios](Usuarios.md) 

## Arquitectura

Partiremos de un objeto básico denominado **Item** que nos servirá para modelar cualquier elemento de la arquitectura y en el que añadiremos operaciones globales
Todos los **Item** van a tener un nombre, una descripción y podrán tener asociada una localización **Location**.

Dentro de los **Item** vamos a distinguir entre documentos **Document**  y objetos físicos a los que vamos a denominar **Property**, que sería cualquier cosa que tenga precio  y/o valor **val**.  Entendemos como valor, no sólo el precio, si no el valor intangible del propio objeto mas allá del precio.   

Tanto **Item**, **Property** y **Document**  son abstracciones para agrupar propiedades comunes.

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

<div hidden>
```
@startuml objetos

object Item {
id
name
description
}
object Document {
file
}

object Expendable {

}

object Element{

}

object QR{
}
object Bill{
}
object Location{

}
object Property{
price
val
}

object Warranty{
initialDate
finalDate
}

Item <|-- Document
Item <|-- Property
Property <|-- Expendable
Property <|-- Element
Property <|-- Location
Document <|-- Bill
Document <|-- Warranty
Document <|-- QR
Item "0..1" *-- "*" Location : is in a 
Element "0..1" o-- "1" Bill : has
Item "1" *-- "1" QR : has
Element "0..1" o-- "1" Warranty : has



note top of Location: All items has a Location even the top Item instance (Home)

@enduml
```
</div>

![](objetos.svg)
