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
![](https://sourcemaking.com/files/v2/content/patterns/Memento.png)

Esta es la implementación básica del patrón, usando la compatibilidad con clases anidadas.
## Ejemplo
Se Captura y externaliza el estado interno de un objeto para que pueda ser restaurado más tarde, sin violar la encapsulación.
`import pickle` 

`class Originator:`

Creamos un memento que contenga una captura de su actual estado. Usamos el recuerdo para restaurar su estado interno.

    def __init__(self):
        self._state = None

    def set_memento(self, memento):
        previous_state = pickle.loads(memento)
        vars(self).clear()
        vars(self).update(previous_state)

    def create_memento(self):
        return pickle.dumps(vars(self))


`def main():`

    originator = Originator()
    memento = originator.create_memento()
    originator._state = True
    originator.set_memento(memento)


`if __name__ == "__main__":`

    main()


### Bibliografía
https://sourcemaking.com/design_patterns/memento