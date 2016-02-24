# Patrón Composite

**Descripción**

Ofrece un marco de diseño de una composición de objetos de profundidad variable, que está basado en un árbol.

### **Ejemplo**

En nuestro sistema de venta de vehículos, queremos representar las empresas cliente, en especial para conocer el número  de  vehículos  de  los  que  disponen  y  proporcionarles  ofertas  de  mantenimiento  para  su  parque  de vehículos.
Las empresas que posean filiales solicitan ofertas de mantenimiento que tengan en cuenta el parque de vehículos de sus filiales.

Una solución inmediata consiste en procesar de forma diferente las empresas sin filiales y las que posean filiales. No obstante esta diferencia en el procesado entre ambos tipos de empresa vuelve a la aplicación más compleja y dependiente de la composición interna de las empresas cliente.

El  patrón  Composite  resuelve  este  problema  unificando  ambos  tipos  de  empresa  y  utilizando  la  composición recursiva. Esta composición recursiva es necesaria puesto que una empresa puede tener filiales que posean ellas mismas  otras  filiales.  Se  trata  de  una  composición  en  árbol  (tomamos  la  hipótesis  de  la  ausencia  de  una  filial común entre dos empresas) tal y como se ilustra en la figura 12.1 donde las empresas madre se sitúan sobre sus filiales.




 

La clase Empresa posee tres métodos públicos de los cuales solo uno es concreto y los otros dos son abstractos. Metodo concreto es agrega vehiculo que no depende de la composición en filiales de la empresa. En cuanto a los otros dos métodos, se implementan en las subclases concretas (agregaFilial solo tiene una implementación vacia en Empresasinfilial y por tanto no se representa en el diagrama de clases).


Estructura

![](https://upload.wikimedia.org/wikipedia/commons/b/be/Uml_composite.png)

Diagrama de clases

 






Participantes

Los participantes del patrón son los siguientes:

•	Componente (Empresa) es la clase abstracta que contiene la interfaz de los objetos de la composición, implementa los métodos comunes e introduce la firma de los métodos que gestionan la composición agregando o suprimiendo componentes 
•	Hoja (Empresasinfilial) es la clase concreta que describe las hojas de la composición (una hoja no posee componentes). 
•	Compuesto (Empresamadre) es la clase concreta que describe los objetos compuestos de la jerarquía. Esta clase posee una asociación de la agregación con la clase Componente.
•	Cliente es la clase de los objetos que acceden a los objetos de la composición y los manipulan


Colaboraciones

Los clientes envían sus peticiones a los componentes a través de la interfaz de la clase Componente

Cuando un componente recibe una petición, reacciona en función de su clase. Si el componente es una hoja procesa una petición tal com se aprecia en la figura.

 

Si el componente es una instancia de la clase Compuesto, realiza un procesado previo, generalmente envía un mensaje  a  cada  uno  de  sus  componentes  y  realiza  un  procesamiento  posterior.  La  figura  12.5  ilustra  este comportamiento de llamada recursiva a otros componentes que van a procesar, en su turno, esta petición bien como hoja o bien como compuesto.

 

Dominios de aplicación 

El patrón se utiliza en los siguientes casos:
•	Es necesario representar jerarquías de composición en un sistema.
•	Los clientes de una composición deben ignorar si  se comunican con objetos compuestos o no 


# 

`public abstract class Empresa `
    `{`
        `protected static double costeUnitarioVehiculo = 5.0;`
        `protected int nVehiculos;`

        `public void agregaVehiculo()`
        `{`
            `nVehiculos = nVehiculos + 1;`
        `}`

        `public abstract double calculaCostemantenimiento();`

        `public abstract bool agregaFilial(Empresa filial);`
    `}`
`}`

          `public class EmpresaSinFilial : Empresa`
    `{`
        `public override bool agregaFilial (Empresa Filial)`
        `{`
            `return false;`
        `}`

        `public override double calculaCostemantenimiento()`
        `{`
            `return nVehiculos * costeUnitarioVehiculo;`
        `}`
    `}`
`}`

    `public class EmpresaMadre  : Empresa`
    `{`
        `protected IList<Empresa> filiales = new List<Empresa>();`

       `public override bool agregaFilial(Empresa filial)`
        `{`
            `filiales.Add(filial);`
            `return true;`
        `}`

        `public override double calculaCosteMantenimiento()`
        `{`
            `double coste = 0.0;`
            `foreach (Empresa filial in filiales)`
                `coste = coste + filial.calculaCostemantenimiento();`
            `return coste + nVehiculos * costeUnitarioVehiculo;`
            

        `}`
    `}`
`}`

        `static void Main(string[] args)`
        `{`
            `Empresa empresa1 = new EmpresaSinFilial();`
           ``empresa1.agregaVehiculo();`
            `Empresa empresa2 = new EmpresaSinFilial();`
            `empresa2.agregaVehiculo();`
            `empresa2.agregaVehiculo();`
            `Empresa grupo = new EmpresaMadre();`
            `grupo.agregaFilial(empresa1);`
            `grupo.agregaFilial(empresa2);`
            `grupo.agregaVehiculo();`
            `Console.WriteLine("Coste de mantenimiento total del grupo: " + grupo.calculaCostemantenimiento());`
        `}`
    `}`
