## Patrón Facade/Fachada (Patron Estructural)

> Los patrones de diseño dan una solución probada y documentada a problemas de desarrollo de software que aparecen en un contexto similar. El patrón de diseño Fachada (Facade) es un tipo de patrón estructural.

**Que es Facade?**

> El patrón fachada **proporciona una interfaz simple para un subsistema complejo**, se usa tambien para  estructurar varios subsistemas en capas, otro punto clave para su aplicación es la necesidad de desacoplar un sistema de sus clientes y de otros subsistemas, haciéndolo más independiente, portable y re-utilizable (es una **interfaz que se ubica entre el cliente y otra interfaz o grupo de interfaces** mas complejas y sirve básicamente para **facilitar el entendimiento y el uso de estas otras interfaces**).

**Porque usar Facade?**

> El patrón fachada viene motivado por la necesidad de **estructurar un entorno de programación** y reducir su complejidad con la división en subsistemas, minimizando las comunicaciones y dependencias entre éstos.

**Estructura**

![](http://1.bp.blogspot.com/-5wJJx_VS5bc/U7vtW1JIy-I/AAAAAAAAA1I/YTJppMr-zi0/s1600/FacadePatterDiagram.png)


> Subclases (ModuleA, ModuleB, ModuleC ): implementan la funcionalidad del subsistema. Realizan el trabajo solicitado por la fachada. No conocen la existencia de la fachada.

> Conoce qué clases del subsistema **son responsables de una determinada petición**, y **delega esas peticiones de los clientes a los objetos** apropiados del subsistema.


**Ejemplo**

![ejemplo](http://3.bp.blogspot.com/-EwuO4jLoE7U/Uo3V_ByO-GI/AAAAAAAAGhc/46b7K5iQiO8/s1600/Esquema+Inmobiliaria+usando+patron+facade.PNG)

**Ventajas e Inconvenientes**

> La principal ventaja del patrón fachada consiste en que para modificar las clases de los subsistemas, **sólo hay que realizar cambios en la interfaz/fachada**, y los clientes pueden permanecer ajenos a ello. Además, y como se mencionó anteriormente, los clientes no necesitan conocer las clases que hay tras dicha interfaz.

> Como inconveniente, si se considera el caso de que **varios clientes necesiten acceder a subconjuntos diferentes de la funcionalidad que provee el sistema**, podrían acabar usando sólo una pequeña parte de la fachada, por lo que sería conveniente utilizar varias fachadas más específicas en lugar de una única global.

**¿Cuando lo podemos implementar?**
>
 1. Se quiera proporcionar una **interfaz sencilla** para un subsistema complejo. 
 2. Se quiera **desacoplar un subsistema** de sus clientes y de otros subsistemas, haciéndolo mas **independiente y portable**. 
 3. Se quiera **dividir los sistemas en niveles**: las fachadas serían el punto de entrada a cada nivel.
