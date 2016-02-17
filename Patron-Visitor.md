# **Patron Visitor**

Construye una operación a realizar en los elementos de un conjunto de objetos. Es posible
agregar nuevas operaciones sin modificar las clases de estos objetos	

El patrón visitor es una forma de separar el algoritmo de la estructura de un objeto.

Es un patrón de comportamiento, que permite definir una operación sobre objetos de una jerarquía de clases sin modificar las clases sobre las que opera. Representa una operación que se realiza sobre los elementos que conforman la estructura de un objeto.

Muy utilizado en compiladores, intérpretes y analizadores de código.

![](https://liberatucodigo.files.wordpress.com/2012/08/estructura.png)

Donde:

*   Visitante (Visitor): Declara una operación de visita para cada elemento concreto en la estructura de objetos, que incluye el propio objeto visitado.
*     Visitante Concreto (ConcreteVisitor1/2): Implementa las operaciones del visitante y acumula resultados como estado local.
*     Elemento (Element): Define una operación “Accept” que toma un visitante como argumento.
*     Elemento Concreto (ConcreteElementA/B): Implementa la operación “Accept”.

Es recomendable usar el patrón Visitor cuando:

* Estructuras jerárquicas (arboles).
* Muchas clases poco relacionadas entre sí.
* Estructura de objetos con diferentes interfaces y posibilidad de ampliación.
* Estructura con altas probabilidades de incluir de nuevos métodos.

https://liberatucodigo.wordpress.com/2012/08/20/visitor-nunca-mas-if-else-switch/
http://dmi.uib.es/~yuhua/APOO07-08/Presentation/visitor.pdf
Codigo

public class Main {
 
   public static void main(String[] args) {
 
      Usuario c = new Cliente();
      // Supongamos que nuestro programa recibe un Usuario x.
      if (c.getTipo().equals("cliente")) {
         System.out.println("Soy un cliente");
         System.out.println("descuento: 10%");
      } else if (c.getTipo().equals("operador")) {
         System.out.println("Soy un operador");
         System.out.println("descuento: 30%");
      }
   }
}
