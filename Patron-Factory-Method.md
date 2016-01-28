Factory Method define una interfaz para crear objetos, pero deja que sean las subclases quienes decidan qué clases instanciar; permite que una clase delegue en sus subclases la creación de objetos.

El patrón Factory Method permite escribir aplicaciones que son más flexibles respecto de los tipos a utilizar difiriendo la creación de las instancias en el sistema a subclases que pueden ser extendidas a medida que evoluciona el sistema. Permite también encapsular el conocimiento referente a la creación de objetos. Factory Method hace también que el diseño sea más adaptable a cambio de sólo un poco más de complejidad. Se utiliza frecuentemente con Template Method. En la sección de ejemplos de código de este patrón presentaremos una implementación de este caso.

Uno de los principales inconvenientes que puede presentar este patrón es que puede requerir crear una nueva clase simplemente para cambiar la clase de Producto.

existen diversas variaciones en la implementación de este patrón, los dos principales casos son los que se indican a continuación:

*  Creador es abstracto y no provee una implementación para el método de creación que declara.



*  Creador es una clase concreta y provee una implementación predeterminada para el método de creación que declara.

![Diagrama de creacion de clases](C:\Users\Josimar\Pictures\Patrones/factory-method.jepg "titulo")