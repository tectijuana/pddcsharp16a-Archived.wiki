#Chain of Responsibility

El patrón Chain of Responsibility construye una cadena de objetos tal que si un objeto de la cadena no puede responder a la solicitud, puede transmitirla a su sucesor y así sucesivamente hasta que uno de los objetos de la cadena responde.

El patrón Chain of Responsibility proporciona una solución para llevar a cabo este mecanismo. Consiste en enlazar  los  objetos  entre  ellos  desde  el  más  específico  (el  vehículo)  al  más  general  (la  marca)  para  formar  la cadena de responsabilidad. La solicitud de la descripción se transmite a lo largo de la cadena hasta que un objeto 
pueda procesarla y enviar la descripción. El  diagrama  de  objetos  UML  de  la  figura  18.1  ilustra  esta  situación  y  muestra  las  distintas  cadenas  de responsabilidad (de izquierda a derecha).

Ejemplo en C#

Presentamos  a  continuación  un  ejemplo  escrito  en  lenguaje  C#.  La  clase  ObjetoBásico  se  describe  a 

continuación. Implementa la cadena de responsabilidad mediante la propiedad siguiente. Los demás métodos 

corresponden con las especificaciones presentadas en la figura 18.2.

```using System; ```

```public abstract class ObjetoBasico ```

```{ ```

 ```public ObjetoBasico siguiente { protected get; set; } ```

 ```private string descripcionPorDefecto() ```

 ```{ ```

 ```return "descripción por defecto"; ```

 ```} ```

 ```protected abstract string descripcion { get; } ```

 ```public string devuelveDescripcion() ```

 ```{ ```

 ```string resultado; ```

 ```resultado = this.descripcion; ```

 ```if (resultado != null) ```

 ```return resultado; ```

 ```if (siguiente != null) ```

 ```return siguiente.devuelveDescripcion(); ```

 ```else ```

 ```return this.descripcionPorDefecto(); ```

 ```} ```

```}```