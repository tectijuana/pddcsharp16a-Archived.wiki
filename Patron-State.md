Patron State: 
Pertenece a los  patrones  de  comportamiento  proporcionan  soluciones  para  organizar  las  interacciones  y  para repartir el procesamiento entre los objetos, este patron permite a un objeto adaptar su comportamiento en función de su estado interno.

Las clases y objetos que participan en este modelo son:

Contexto (Cuenta)
define la interfaz de interés para los clientes mantiene una instancia de una subclase ConcreteState que define el estado actual.

Estado (Estado)
define una interfaz para encapsular el comportamiento asociado con un estado particular del contexto.

Estado de hormigón (RedState, SilverState, GoldState)
cada subclase implementa un comportamiento asociado con un estado de Contexto

Este código estructural demuestra el patrón de Estado que permite que un objeto se comporta de manera diferente dependiendo de su estado interno. La diferencia de comportamiento se delega a los objetos que representan este estado.

https://ideone.com/JwsiA8
`
        using System;
 
     namespace DoFactory.GangOfFour.State.Structural
     {
       class MainApp
       {
         static void Main()
          {
           Context c = new Context(new ConcreteStateA());
 
           // Issue requests, which toggles state
            c.Request();
            c.Request();
            c.Request();
            c.Request();
 
           // Wait for user
            Console.ReadKey();
             }
            }
 
            /// <summary>
          abstract class State
          {
           public abstract void Handle(Context context);
           }
 
           /// <summary>
           class ConcreteStateA : State
            {
            public override void Handle(Context context)
             {
             context.State = new ConcreteStateB();
             }
            }
 
         /// <summary>
         class ConcreteStateB : State
         {
           public override void Handle(Context context)
            {
              context.State = new ConcreteStateA();
            }
         }
 
         /// <summary>
        class Context
       {
         private State _state;
 
         // Constructor
        public Context(State state)
        {
         this.State = state;
          }
 
        // Gets or sets the state
         public State State
          {
           get { return _state; }
           set
            {
              _state = value;
               Console.WriteLine("State: " +
                 _state.GetType().Name);
              }
             }
 
            public void Request()
          {
             _state.Handle(this);
          }
          }
         }
`