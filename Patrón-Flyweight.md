## EL patron de diseño flyweight, tambien conocido como el patron de peso ligero.

_No se trata de crear muchos objetos de forma dinámica, sino de crear sólo un objeto intermedio para cada entidad concreta._


**Patrón de diseño Flyweight comparte estados para soportar un gran numero de objetos pequeños aumentando la eficiencia en espacio de memoria a costo de tiempo y recursos de procesamiento.**


_sirve para eliminar o reducir la redundancia cuando tenemos gran cantidad de objetos que contienen información idéntica, además de lograr un equilibrio entre flexibilidad y rendimiento_

**Intención:**

1. Reducir el numero de objetos  de muy bajo nivel en un sistema mediante.
1. Describir cómo compartir objetos para permitir su uso en granularidades finas sin costo prohibitivo

**Donde utilizar este patron:**

1.   Para eliminar o reducir la redundancia cuando se tiene gran cantidad de objetos que contienen la misma información.
1.  Cuando la memoria es crítica para el rendimiento de la aplicación.
1.  La aplicación no depende de la identidad de los objetos.


**Cada objeto "Flyweight " se divide en dos partes:**
*  la (extrínseca) parte dependiente del estado.
*  la parte(intrínseca) independiente del Estado.

 Estado intrínseca se almacena (compartido) en el objeto de Flyweight. Estado extrínseca se almacena o se calcula por los objetos del cliente, y se pasa al peso mosca cuando se invocan sus operaciones.

![Diagrama uml](http://1.bp.blogspot.com/-493cOQ56d18/VEVVedv0OyI/AAAAAAAABnE/IXMa9m-YnKo/s1600/00.jpg)

[Explicacion del patron flyweight](https://www.youtube.com/watch?v=R9KO6sojNTE)

[https://www.remoteinterview.io/online-c-compiler](Online Compiler)


