# Patrón de diseño: Template Method

## Propósito

Define en una operación el esqueleto de un algoritmo, delegando en las subclases algunos de sus pasos. Permite que las subclases redefinan ciertos pasos de un algoritmo sin cambiar su estructura.

## Aplicación

El método de plantilla está diseñado para frameworks, donde cada cual implementa las partes de la arquitectura de un ámbito, dejando espacios para personalizar las opciones. 

## ¿Cuándo usar el patrón?

Cuando se quiere dejar que las subclases que se implementan tengan un comportamiento que pueda variar y cuando se quiere evitar la duplicación en el código haciendo que la estructura general de flujo de trabajo, esté implementada una vez en el algoritmo de clase abstracta, y las variaciones necesarias son implementadas en cada de las subclases.

## UML

![](https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Template_Method_UML.svg/468px-Template_Method_UML.svg.png)

## Referencias

Johnson, Ralph, et al. "Design Patterns." Elements of Reusable Object-Oriented Software Addison-Wesley, Reading (1995).

«Template Method UML» de Giacomo Ritucci - Trabajo propio. Disponible bajo la licencia CC BY-SA 3.0 vía Wikimedia Commons - https://commons.wikimedia.org/wiki/File:Template_Method_UML.svg#/media/File:Template_Method_UML.svg