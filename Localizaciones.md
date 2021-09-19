# Introducción
En este módulo vamos a manejar la gestión de Localizaciones.
# Casos de uso
<!--
@startuml usercasesLoc
left to right direction
actor "Admin" as adm
User <|-- adm
rectangle Location {
  
usecase UC1 as "Añadir Localización 
--
El administrador añadirá una nueva localización. 
==
**Campos obligatorios**
Nombre:
Descripción:
Localización padre:
--
**Campos opcionales**
Precio:
Valor: (HIGH,MEDIUM,LOW) "

usecase UC2 as "Borrar localizaciones
==
El admin podrá borrar una localización, **si no tiene elementos asociados**
En caso de existir elementos asociados, se permitirá la opción de borrar también los elementos asociados"

usecase UC3 as "Ver Localización
==
**Filtros opcionales**
--
Localización padre"

usecase UC4 as "Ver objetos asociados a una localización
==
Listar los Items asociados a cualquier localización
--
**Filtros opcionales**
Tipo de objeto: listbox multivaluada
Mostrar objetos de localizaciones hijas como checkbox "

}
adm-rigth-> UC1
User-rigth-> UC3
adm-rigth-> UC2
User-righ-> UC4
(UC3) <|-- (UC4)
@enduml
-->
![](usercasesLoc.svg)

