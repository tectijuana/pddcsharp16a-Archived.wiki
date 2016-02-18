# Patron Observador

El patrón Observer tiene como objetivo construir una dependencia entre un sujeto y los observadores de modo  que cada modificación del sujeto sea notificada a los observadores para que puedan actualizar su estado.
Dominios de aplicación
El patrón se utiliza en los casos siguientes:

●Una modificación en el estado de un objeto genera modificaciones en otros objetos que se determinan  dinámicamente; 

●Un  objeto  quiere  avisar  a  otros  objetos  sin  tener  que  conocer  su  tipo,  es  decir  sin  estar  fuertemente  acoplado a ellos; 

● No se desea fusionar dos objetos en uno solo.

### Estructura
![](https://upload.wikimedia.org/wikipedia/commons/9/97/EstructuraPatronObservador.png)

## Ejemplo
    using System.Collections.Generic;
    public abstract class Sujeto {
    protected IList<Observador> observadores = new List<Observador>();

    public void agrega(Observador observador) {
    observadores.Add(observador);
    }

    public void suprime(Observador observador) {
    observadores.Remove(observador);
    }

    public void notifica() {
    foreach (Observador observador in observadores)
    observador.actualiza(); 
     }
    }

**El código fuente de la interfaz Observador es muy simple puesto que sólo contiene la firma del método actualiza.**

    public interface Observador {
    void actualiza();
    }


**El código fuente de la clase Vehiculo aparece a continuación. Contiene dos atributos y los accesos de lectura y escritura para ambos atributos. Los dos accesos de escritura invocan al método notifica.**


    using System;
    public class Vehiculo : Sujeto {
    protected string _descripcion;
    protected double _precio;

    public string descripcion
    { 
     get {return _descripcion;}
     set { 
       _descripcion = value;
        this.notifica();
      }
    }  
	  
    public double precio { 
    get { return _precio; }

    set {
	 _precio = value;
	 this.notifica();
        }
       }
     } 

**La clase VistaVehiculo gestiona un texto que contiene la descripción y el precio del vehículo asociado (el sujeto). Este texto se actualiza tras cada notificación en el cuerpo del método actualiza. El método redibuja imprime este texto por pantalla**

    using System;
    public class VistaVehiculo : Observador {
    protected Vehiculo vehiculo;
    protected string texto = "";
 
    public VistaVehiculo(Vehiculo vehiculo) {
    this.vehiculo = vehiculo;
    vehiculo.agrega(this);
    actualizaTexto();
    }

    protected void actualizaTexto()  {
       texto = "Descripción " + vehiculo.descripcion + " Precio: " + vehiculo.precio;
     }

    public void actualiza() {
    actualizaTexto();
    this.redibuja();
    }

    public void redibuja(){ 
    Console.WriteLine(texto);
    }

}`

**Por último, la clase Usuario incluye el programa principal. Este programa crea un vehículo y a continuación una vista a la que le pide la visualización. A continuación se modifica el precio y la vista se refresca. A continuación se crea una segunda vista que se asocia al mismo vehículo. El precio se modifica de nuevo y ambas vistas se refrescan.**

    using System;
    public class Usuario {
    static void Main(string[] args) {
    Vehiculo vehiculo = new Vehiculo();
    vehiculo.descripcion = "Vehículo económico";   vehiculo.precio = 5000.0;
    VistaVehiculo vistaVehiculo = new VistaVehiculo(vehiculo);
    vistaVehiculo.redibuja();
    vehiculo.precio = 4500.0;
    VistaVehiculo vistaVehiculo2 = new VistaVehiculo(vehiculo);
    vehiculo.precio = 5500.0;
     }
    }


**Consecuencias**

Las consecuencias de aplicar este patrón pueden ser tanto beneficiosas como pueden perjudicar algunos aspectos. Por una parte abstrae el acoplamiento entre el sujeto y el observador, lo cual es beneficioso ya que conseguimos una mayor independencia y además el sujeto no necesita especificar los observadores afectados por un cambio. Por otro lado, con el uso de este patrón ocurre que vamos a desconocer las consecuencias de una actualización, lo cual, dependiendo del problema, puede afectarnos en mayor o menor medida (por ejemplo, al rendimiento).

