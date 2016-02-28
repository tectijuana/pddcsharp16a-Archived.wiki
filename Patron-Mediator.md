#  _**Introducción**_

Define un objeto que encapsula como interactúan un conjunto de objetos. Promueve un bajo acoplamiento al evitar que los objetos se refieran unos a otros explícitamente, y permite variar la interacción entre ellos de forma independiente.

## Clasificación del Patrón

Patrón de Comportamiento.

## Intención	

Simplificar la comunicación entre los objetos de un sistema introduciendo un único objeto que gestiona la distribución de mensajes entre los otros.

## Motivación

Cuando muchos objetos interactúan con otros objetos, se puede formar una estructura muy compleja, con objetos con muchas conexiones con otros objetos. En un caso extremo cada objeto puede conocer a todos los demás objetos. Para evitar esto el patrón Mediator encapsula el comportamiento de todo un conjunto de objetos en un solo objeto.

## Diagrama UML

![](http://4.bp.blogspot.com/_g6wafSTV6k0/ShdK4s5Uh8I/AAAAAAAAAEo/NaBcCJFV7Gc/s320/Mediator_design_pattern.png)

## Participantes

Mediator: Define una interface para comunicarse con los objetos colegas.

ConcreteMediator: Implementa el comportamiento cooperativo entre los colegas (como se comunican entre ellos). Además, los conoce y mantiene.

Colleagues: Cada colega conoce su mediador, y usa a este para comunicarse con otros colegas.

## Colaboraciones

Los colegas envían y reciben requerimientos (requests) de un objeto mediador. El mediador implementa como se comunican los colegas.

>######Germán Verdoza González -12211479
>######Gómez Cuandón Julio Cesar -12211462  