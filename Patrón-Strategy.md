## Patrón de diseño Strategy
El patrón **_strategy_** tiene como objetivo adaptar el comportamiento y los algoritmos de un objeto en función de una necesidad sin cambiar las interacciones de este objeto con los clientes.

Esta necesidad puede de relieve en base a aspectos tales como la presentación, la eficacia en tiempo de ejecución o en memoria, la elección de algoritmos, la representación interna, etc. Aunque evidentemente no se trata de una necesidad funcional de cara a los clientes del objeto pues las interacciones entre el objeto y sus clientes deben permanecer inmutables. 

**Nombre:** Strategy.

**Clasificación:** Comportamiento (GoF)

**Otros nombres:** Policy (Política)

**Intención:** Estructurar una familia de
algoritmos de modo que sus clientes puedan
intercambiarlos en tiempo de ejecución

**Aplicabilidad:**
Se necesitan variantes de un mismo algoritmo
+ Compresión de archivos en múltiples formatos
+ Diferentes mecanismos de autenticación.

#### Estructura
![](https://upload.wikimedia.org/wikipedia/commons/3/32/Strategy_Pattern.jpg)
#### Participantes
+ **Strategy:** declara una interfaz común para todos las
variantes de un algoritmo

+ **ConcreteStrategyX:** implementa una variante del algoritmo

- **Context:** es el responsable de crear y mantener
una referencia a una estrategia concreta.

## Ejemplo

El ejemplo esta basado en la visualización del catalogo de vehículos, simulado aquí simplemente mediante salidas por pantalla. 

> La interfaz _DibujaCatalogo_ incluye el método dibuja que recibe como parámetro una lista de instancias de _VistaVhiculo_.
     
     using System.Collections.Generic;

     public interface DibujaCatalogo
     {
         void dibuja(IList<VistaVehiculo> contenido);
     } 

> La clase _DibujaUnVehiculoPorLinea_ implementa el método _dibuja_ mostrando un vehículo por cada línea
(imprime un salto de línea tras mostrar un vehículo).

    using System;
    using System.Collections.Generic;

    public class DibujaUnVehiculoPorLinea : DibujaCatalogo
    {
        public void dibuja(IList<VistaVehiculo> contenido)
        {
            Console.WriteLine(
            "Dibuja los vehículos mostrando un vehículo por línea");
            foreach (VistaVehiculo vistaVehiculo in contenido)
            {
                vistaVehiculo.dibuja();
                Console.WriteLine();
            }
            Console.WriteLine();
        }
    }

>La clase _DibujaTresVehiculosPorLinea_ implementa el método _dibuja_ mostrando tres vehículos por línea
(imprime un salto de línea tras mostrar tres vehículos).

     using System;
     using System.Collections.Generic;

     public class DibujaTresVehiculosPorLinea : DibujaCatalogo
     {
         public void dibuja(IList<VistaVehiculo> contenido)
         {
             int contador;
             Console.WriteLine("Dibuja los vehículos mostrando tres vehículos por línea");
             contador = 0;
             foreach (VistaVehiculo vistaVehiculo in contenido)
             {
                 vistaVehiculo.dibuja();
                 contador++;
                 if (contador == 3)
                 {
                     Console.WriteLine();
                     contador = 0;
                 }
                 else
                     Console.Write(" ");
            }
            if (contador != 0)
                Console.WriteLine();
            Console.WriteLine();
        }
     }

>La _clase VistaVehiculo_ que dibuja un vehículo tiene el código que se muestra a continuación.

>Conviene observar que el método _dibuja_ de _VistaVehiculo_, en el caso de esta simulación, es idéntico
para la visualización en una línea que en tres líneas, lo cual no suele ser el caso en la realidad de una
interfaz gráfica.

     using System;

     public class VistaVehiculo
     {
         protected string descripcion;

         public VistaVehiculo(string descripcion)
         {
             this.descripcion = descripcion;
         }
         public void dibuja()
         {
             Console.Write(descripcion);
         }
    }

>La clase _VistaCatalogo_ posee un constructor que recibe como parámetro una instancia de una de las clases de
implementación de _DibujaCatalogo_, instancia que se memoriza en el atributo _dibuja_. Este constructor inicializa
a su vez el contenido que normalmente debería leerse desde una base de datos.

El método _dibuja_ redirige la llamada hacia la instancia memorizada en _dibujo_. Pasa como parámetro una
referencia hacia el contenido del catálogo.

     using System.Collections.Generic;

     public class VistaCatalogo
     {
         protected IList<VistaVehiculo> contenido =
         new List<VistaVehiculo>();
         protected DibujaCatalogo dibujo;

         public VistaCatalogo(DibujaCatalogo dibujo)
         {
             contenido.Add(new VistaVehiculo("vehículo económico"));
             contenido.Add(new VistaVehiculo("vehículo especial"));
             contenido.Add(new VistaVehiculo("vehículo rápido"));
             contenido.Add(new VistaVehiculo("vehículo confortable"));
             contenido.Add(new VistaVehiculo("vehículo deportivo"));
             this.dibujo = dibujo;
         }

         public void dibuja()
         {
             dibujo.dibuja(contenido);
         }
     }

>Por último, el programa principal está implementado mediante la clase _Usuario_. Éste crea dos instancias de
_VistaCatalogo_, la primera está configurada para realizar un dibujo en tres líneas. La segunda instancia está
configurada para realizar un dibujo en una línea. Tras haberlas creado, el programa principal invoca al método
_dibuja_ de sus instancias.

     public class Usuario
     {
         static void Main(string[] args)
         {
             VistaCatalogo vistaCatalogo1 = new VistaCatalogo(new
             DibujaTresVehiculosPorLinea());
             vistaCatalogo1.dibuja();
             VistaCatalogo vistaCatalogo2 = new VistaCatalogo(new
             DibujaUnVehiculoPorLinea());
             vistaCatalogo2.dibuja();
         }
     }

>La ejecución de este programa produce el resultado siguiente, que muestra claramente cómo el comportamiento
del método _dibuja_ está configurado por la instancia que se pasa como parámetro al constructor.

>Dibuja los vehículos mostrando tres vehículos por línea
>vehículo económico vehículo amplio vehículo rápido
>vehículo confortable vehículo deportivo
>
>Dibuja los vehículos mostrando un vehículo por línea

>vehículo económico

>vehículo amplio

>vehículo rápido

>vehículo confortable

>vehículo deportivo