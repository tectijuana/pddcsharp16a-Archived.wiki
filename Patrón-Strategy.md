### Patron de diseño Strategy

> Nombre y clasificación: Strategy.
Comportamiento (GoF)

> Otros nombres: Policy (Política)

> Intención: Estructurar una familia de
algoritmos de modo que sus clientes puedan
intercambiarlos en tiempo de ejecución

> Motivación:

> Aplicabilidad:
> Se necesitan variantes de un mismo algoritmo
> Compresión de archivos en múltiples formatos
> Diferentes mecanismos de autenticación.

### Estructura


###Participantes
> IStrategy: declara una interfaz común para todos las
variantes de un algoritmo

> StrategyX: implementa una variante del algoritmo

> StrategyClient: es el responsable de crear y mantener
una referencia a una estrategia concreta