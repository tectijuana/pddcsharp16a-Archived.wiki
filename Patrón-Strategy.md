### Patrón de diseño Strategy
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
una referencia a una estrategia concreta