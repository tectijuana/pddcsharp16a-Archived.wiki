## EL patron de diseño flyweight, tambien conocido como el patron de peso ligero.

_sirve para eliminar o reducir la redundancia cuando tenemos gran cantidad de objetos que contienen información idéntica, además de lograr un equilibrio entre flexibilidad y rendimiento_

El patrón Flyweight _describe cómo compartir objetos para permitir su uso en granularidades finas sin costo prohibitivo._ 

**Cada objeto "Flyweight " se divide en dos partes:**
*  la (extrínseca) parte dependiente del estado.
*  la parte(intrínseca) independiente del Estado.

 Estado intrínseca se almacena (compartido) en el objeto de Flyweight. Estado extrínseca se almacena o se calcula por los objetos del cliente, y se pasa al peso mosca cuando se invocan sus operaciones.

[Explicacion del patron flyweight](https://www.youtube.com/watch?v=R9KO6sojNTE)

