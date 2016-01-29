El patrón Adapter sirve para hacer que dos interfaces, en principio diferentes, puedan comunicarse. 
Para ello añadiremos un adaptador intermedio, que se encargará de realizar la conversión de una interface a otra.

Este patrón se utiliza generalmente cuándo ya existe una interface, pero no podemos (o no queremos) usarla. Por ejemplo, cuando tenemos que utilizar librerías externas. 

Convierte la interfaz de una clase en otra interfaz que el cliente espera. Adapter permite a las clases trabajar juntas, lo que de otra manera no podría hacerlo debido a sus interfaces incompatibles.

Se aplica cuando:
* Se desea usar una clase existente, y su interfaz no se iguala con la necesitada.
* Cuando se desea crear una clase reusable que coopera con clases no relacionadas, es decir, las clases no tienen necesariamente interfaces compatibles.

![](http://s22.postimg.org/u0lo5ztht/Patron_Adpater.jpg)

Sus componentes son:
* Target: define la interfaz específica del dominio que Client usa.
* Client: colabora con la conformación de objetos para la interfaz Target.
* Adaptee: define una interfaz existente que necesita adaptarse
* Adapter: adapta la interfaz de Adaptee a la interfaz Target

`public interface Documento
        {
            string contenido { set; }
            void dibuja();
            void imprime();
        }`
`


        //La clase DocumentoHtml es el ejemplo de clase que implementa la interfaz Documento.
        public class DocumentoHtml : Documento
        {
            protected string _contenido;
            public string contenido
            {
                protected get
                {
                    return _contenido;
                }

                set
                {
                    _contenido = value;
                }
            }

            public void dibuja()
            {
                Console.WriteLine("Dibuja el documento HTML: " + contenido);
            }

            public void imprime()
            {
                Console.WriteLine("Imprime el documento HTML: " + contenido);
            }
        }

        //La clase ComponentePdf representa el componente existente que se quiere integrar en la aplicación. Su diseño es 

        //independiente  de  la  aplicación  y,  en  particular,  de  la  interfaz  Documento.  Esta  clase  tendrá  que  adaptarse  a 

        //continuación.

        public class ComponentePdf 
        { 
            protected string contenido; 
            public void obtenerpdf(string contenido)
            {
                this.contenido = contenido;
            }

            public void prepararpfd()
            {
                Console.WriteLine("Mostrar PDF: Comienzo");
            }

            public void actualizarpdf()
            {
                Console.WriteLine("Mostrar contenido PDF: " + contenido);
            }

            public void finalizarpdf()
            {
                Console.WriteLine("Mostrar PDF: Fin");
            }

            public void imprimirpdf()
            {
                Console.WriteLine("Imprimir PDF: " + contenido);
            }
        }

        //La clase DocumentoPdf representa el adaptador. Está asociada a la clase ComponentePdf mediante el atributo 

        //herramientaPdf que se asocia con el objeto adaptado.

        public class DocumentoPdf : Documento
        {
            protected ComponentePdf hrrafdf = new ComponentePdf();
            public string contenido
            {
                set
                {
                    hrrafdf.obtenerpdf(value);
                }
            }

            public void dibuja()
            {
                hrrafdf.prepararpfd();
                hrrafdf.actualizarpdf();
                hrrafdf.finalizarpdf();
            }

            public void imprime()
            {
                hrrafdf.imprimirpdf();
            }
        }



        static void Main(string[] args)
        {
            Documento documento1, documento2;
            documento1 = new DocumentoHtml();
            documento1.contenido = "Hello";
            documento1.dibuja();
            Console.WriteLine();
            documento2 = new DocumentoPdf();
            documento2.contenido = "Hola";
            documento2.dibuja();
            Console.ReadKey();
        }
`

[Video de Patron de Diseño](https://www.youtube.com/watch?v=4Z-OO56pKOE)

El patrón Adapter nos abre el camino hacia el segundo grupo de patrones propuestos por el Gang of Four: los patrones estructurales. Si bien los patrones de creación definían la forma en la que los objetos son instanciados, los patrones estructurales se basan en la forma en la que un conjunto de clases se relacionan entre sí para proporcionar una funcionalidad compleja, proporcionando una estructura para conseguir lograr ese objetivo.

![](http://2.bp.blogspot.com/-ccf9k5DGa6U/U6tTYRmf2hI/AAAAAAAAAzw/u_2N7VyKskk/s1600/Adapter+Pattern.png)