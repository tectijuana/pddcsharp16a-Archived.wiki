Presentacion en csharp PDD :100:

El patrón de diseño Prototype (Prototipo), tiene como finalidad crear nuevos objetos duplicándolos, clonando una instancia creada previamente.

Este patrón especifica la clase de objetos a crear mediante la clonación de un prototipo que es una instancia ya creada. La clase de los objetos que servirán de prototipo deberá incluir en su interfaz la manera de solicitar una copia, que será desarrollada luego por las clases concretas de prototipos.

 Using System;
// "Prototipo"


using System;
 // "Prototipo"
 abstract class Prototipo {

	private string _id;

	public Prototipo( string id ) {
		_id = id;
	}

	public string ID {
		get{ return _id; }
	}

	abstract public Prototipo Clone();
 }

class ClaseConcreta1 : Prototipo {
	public ClaseConcreta1 ( string id ) : base ( id ) {}

	override public Prototipo Clone() {
 		// Copia superficial
		return (Prototipo)this.MemberwiseClone();
 	}
 }

 class Prototipo[[Client]] {
 		ClaseConcreta1 p1 = new ClaseConcreta("Clone-I");
		ClaseConcreta1 c1 = (ClaseConcreta1) p1.Clone();
 		Console.WriteLine( "Clonación: {0}", c1.ID );		
 	}
 }
 abstract class Prototipo {

 	private string _id;

	public Prototipo( string id ) {
		_id = id;
 	}

	public string ID {
		get{ return _id; }
	}

	abstract public Prototipo Clone();
 }

 class ClaseConcreta1 : Prototipo {
	public ClaseConcreta1 ( string id ) : base ( id ) {}

	override public Prototipo Clone() {
		// Copia superficial
		return (Prototipo)this.MemberwiseClone();
	}
 }

 class Prototipo[[Client]] {
 		ClaseConcreta1 p1 = new ClaseConcreta("Clone-I");
		ClaseConcreta1 c1 = (ClaseConcreta1) p1.Clone();
		Console.WriteLine( "Clonación: {0}", c1.ID );		
 	}
 }