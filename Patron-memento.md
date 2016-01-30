El patrón memento es un patrón de diseño de software, y está catalogado como un patrón de comportamiento 
Se utiliza para guardar el estado de un objeto y poder luego restaurar el objeto a un estado previo 
También sirve para guardar una colección de estados sucesivos que puede tener un objeto y poder luego restaurar el objeto a un estado previo. 
Cuando hablamos de estado de un objeto, debemos entender, los valores que ese objeto tiene en sus variables miembro.

 Participantes

Memento

    Guarda el estado interno del objeto Creador. El memento puede guardar tanta información del estado interno del creador como sea necesario a discreción del creador
    Protege frente a accesos de otros objetos que no sean el creador. Los mementos tienen realmente dos interfaces. El Conserje ve una interfaz reducida del Memento -sólo puede pasar el memento a otros objetos-. El Creador, por el contrario, ve una interfaz amplia, que le permite acceder a todos los datos necesarios para volver a su estado anterior. Idealmente, sólo el creador que produjo el memento estaría autorizado a acceder al estado interno de éste. 

Creador

    Crea un memento que contiene una instantánea de su estado interno actual. - usa el memento para volver a su estado anterior 

Conserje

    Es responsable de guardar en lugar seguro el memento.
    Nunca examina los contenidos del memento, ni opera sobre ellos. 



Aplicabilidad
El patrón Memento es aplicable cuando:
· Todo o parte del estado de un objeto debe ser guardado para ser restaurado más tarde.
· Cuando una interfaz directa para obtener el estado de un objeto exponga detalles de su
implementación.

![](http://jms32.eresmas.net/web2008/documentos/informatica/documentacion/logica/patrones/memento/imgMeneto01.gif)

Consecuencias
- Los mementos podrían producir un coste considerable si el Creador -debe copiar grandes cantidades de información para guardarlas en el memento