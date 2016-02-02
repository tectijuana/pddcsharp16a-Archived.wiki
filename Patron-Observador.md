# Patron Observador

El patrón Observer tiene como objetivo construir una dependencia entre un sujeto y los observadores de modo  que cada modificación del sujeto sea notificada a los observadores para que puedan actualizar su estado.
Dominios de aplicación
### El patrón se utiliza en los casos siguientes:

●Una modificación en el estado de un objeto genera modificaciones en otros objetos que se determinan  dinámicamente; 

●Un  objeto  quiere  avisar  a  otros  objetos  sin  tener  que  conocer  su  tipo,  es  decir  sin  estar  fuertemente  acoplado a ellos; 

● No se desea fusionar dos objetos en uno solo.

Ejemplo

`using System.Collections.Generic;`
`public abstract class Sujeto`
`{`
 `protected IList<Observador> observadores =`
 `new List<Observador>();`
 `public void agrega(Observador observador)`
 `{`
 `observadores.Add(observador);`
 `}`
 `public void suprime(Observador observador)`
 `{`
 `observadores.Remove(observador);`
 `}`
 `public void notifica()`
 `{`
 `foreach (Observador observador in observadores)`
 `observador.actualiza();`
 `}`
`} `

`public interface Observador`
`{`
 `void actualiza();`
`}`

`using System;`
`public class Vehiculo : Sujeto`
`{`
 `protected string _descripcion;`
 `protected double _precio;`
 `public string descripcion`
 `{`
 `get`
 `{`
 `return _descripcion;`
 `}`
 `set`
 `{`
 `_descripcion = value;`
 `this.notifica();`
 `}`
 `}   public double precio`
 `{`
 `get`
 `{`
 `return _precio;`
 `}`
 `set`
 `{`
 `_precio = value;`
 `this.notifica();`
 `}`
 `}`
`} `

`using System;`
`public class VistaVehiculo : Observador`
`{`
 `protected Vehiculo vehiculo;`
 `protected string texto = "";`
 `public VistaVehiculo(Vehiculo vehiculo)`
 `{`
 `this.vehiculo = vehiculo;`
 `vehiculo.agrega(this);`
 `actualizaTexto();`
 `}`
 `protected void actualizaTexto()`
 `{`
 `texto = "Descripción " + vehiculo.descripcion +`
 `" Precio: " + vehiculo.precio;`
 `}`
 `public void actualiza()`
 `{`
 `actualizaTexto();`
 `this.redibuja();`
 `}`
 `public void redibuja()`
 `{`
 `Console.WriteLine(texto);`
 `}`
`}`

`using System;`
`public class Usuario`
`{`
 `static void Main(string[] args)`
 `{`
 `Vehiculo vehiculo = new Vehiculo();`
 `vehiculo.descripcion = "Vehículo económico";   vehiculo.precio = 5000.0;`
 `VistaVehiculo vistaVehiculo = new VistaVehiculo(vehiculo);`
 `vistaVehiculo.redibuja();`
 `vehiculo.precio = 4500.0;`
 `VistaVehiculo vistaVehiculo2 = new VistaVehiculo(vehiculo);`
 `vehiculo.precio = 5500.0;`
 `}`
