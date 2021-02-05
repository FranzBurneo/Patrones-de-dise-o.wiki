# Memento
![](https://refactoring.guru/images/patterns/content/memento/memento-en.png)

Memento pertenece al grupo de los patrones de diseño de comportamiento, este patrón permite guardar y restaurar el estado anterior de un objeto sin revelar los detalles de su implementación.

El patrón de diseño de Memento define tres roles distintos:

1. _Originador_: el objeto que sabe cómo guardarse a sí mismo.
2. _Cuidador_: el objeto que sabe por qué y cuándo el Originador necesita guardarse y restaurarse a sí mismo.
3. _Memento_: la caja de seguridad que escribe y lee el Originador y el cuidador lo guía.
## Problema
Restaurar un objeto a su estado anterior. _Ejemplo:_ operaciones de "deshacer" o "reparar"
## Estructura

### Bibliografía
https://sourcemaking.com/design_patterns/memento