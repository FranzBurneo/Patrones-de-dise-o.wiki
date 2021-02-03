# **Abstract Factory**
Abstract Factory pertenece al grupo de los patrones de diseño de creación, este patrón permite la producción de familias de objetos relacionados sin especificar clases en concreto.
## Problema
Para realizar una plataforma - aplicación portátil, se debe encapsular las dependencias de la plataforma. Estas "plataformas" pueden incluir: sistema de ventanas, sistema operativo, base de datos, etc. Con demasiada frecuencia, esta encapsulación no está diseñada de antemano, y muchas _#ifdef_ declaraciones de casos con opciones para todas las plataformas soportadas actualmente comienzan a procrearse como conejos a lo largo del código.
## Estructura
![](https://refactoring.guru/images/patterns/diagrams/abstract-factory/structure-indexed.png)
1. **Los productos abstractos** declaran interfaces para agrupar productos distintos pero que están relacionados, los cuales forman una familia de productos.
2. **Los productos concretos** tienen diversidad de implementación en productos abstractos, los cuales se agrupan por variantes. Cada producto se debe implementar en todas las variantes posibles.
3. La interfaz **ABSTRACT FACTORY** declara un conjunto de métodos para crear cada uno de los productos abstractos.
4. **Factores Concretos** implementa  la creación de métodos de Abstract factory. Cada factor en concreto corresponde a una específica variación de productos y crea solo esas variantes de producto.
5. Aunque los factores concretos instancian productos concretos
## Ejemplo
Este ejemplo ilustra cómo se puede utilizar el patrón **Abstract Factory** para crear elementos de interfaz de usuario multiplataforma sin acoplar el código del cliente a clases de interfaz de usuario concretas, manteniendo todos los elementos creados coherentes con un sistema operativo seleccionado.
![](https://refactoring.guru/images/patterns/diagrams/abstract-factory/example.png)

### Bibliografía
https://refactoring.guru/design-patterns/abstract-factory