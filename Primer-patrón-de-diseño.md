# **Abstract Factory**
![](https://refactoring.guru/images/patterns/content/abstract-factory/abstract-factory-en.png)

Abstract Factory pertenece al grupo de los patrones de diseño de creación, este patrón permite la producción de familias de objetos relacionados sin especificar clases en concreto.
## Problema
Para realizar una plataforma - aplicación portátil, se debe encapsular las dependencias de la plataforma. Estas "plataformas" pueden incluir: sistema de ventanas, sistema operativo, base de datos, etc. Con demasiada frecuencia, esta encapsulación no está diseñada de antemano, y muchas _#ifdef_ declaraciones de casos con opciones para todas las plataformas soportadas actualmente comienzan a procrearse como conejos a lo largo del código.
## Usabilidad
Se usa Abstract Factory cuando su código necesite trabajar con varias familias de productos relacionados, pero no desea que dependa de las clases concretas de esos productos; pueden ser desconocidos de antemano o simplemente desea permitir una futura extensibilidad.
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
### Funciona así:
Cuando inicia una aplicación, comprueba el tipo de sistema operativo actual. Se usa esta información para crear un objeto de fábrica a partir de una clase que coincide con el sistema operativo. El resto del código usa esta fábrica para crear elementos de IU. Esto evita que se cree elementos incorrectos.
En este enfoque, el código del cliente no depende de clases en concreto y elementos de interfaz de usuario siempre que funcione con estos objetos a través de sus interfaces abstractas.
Como resultado, no es necesario modificar el código del cliente cada vez que agrega una nueva variación de los elementos de la interfaz de usuario a su aplicación. Solo tiene que crear una nueva clase de fábrica que produzca de usuario a su aplicación. Solo se crea una nueva clase fábrica que produzca estos elementos y modificar ligreamente el código de inicialización para que se seleccione la clase cuando sea apropiado.
### Code:
La interfaz de fábrica abstracta declara un conjunto de métodos que 
 devuelven diferentes productos abstractos. Estos productos se denominan 
 una familia y están relacionados por un tema o concepto de alto nivel. 
 Los productos de una familia suelen poder colaborar entre 
 ellos mismos. Una familia de productos puede tener varias variantes, 
 pero los productos de una variante son incompatibles con los / productos de otra variante. 

`interface GUIFactory is`

    method createButton():Button
    method createCheckbox():Checkbox

a una única variante. La fábrica garantiza que los 
 productos resultantes son compatibles. Las firmas de los 
 métodos de la fábrica concreta devuelven un producto abstracto, mientras que dentro 
 del método se instancia un producto concreto. 

`class WinFactory implements GUIFactory is`

     method createButton():Button is
        return new WinButton()
    method createCheckbox():Checkbox is
        return new WinCheckbox()

Cada fábrica de hormigón tiene una variante de producto correspondiente. 

`class MacFactory implements GUIFactory is`

     method createButton():Button is
        return new MacButton()
    method createCheckbox():Checkbox is
        return new MacCheckbox()

Cada producto distinto de una familia de productos debe tener una 
 interfaz 
 base . Todas las variantes del producto deben implementar esta interfaz.

`interface Button is`

    method paint()

Los productos de hormigón son creados por las correspondientes 
 fábricas de hormigón.

`class WinButton implements Button is`

    method paint() is

Renderiza un botón en estilo Windows.

`class MacButton implements Button is`

    method paint() is
Renderiza el botón en estilo macOS

Aquí está la interfaz base de otro producto. Todos los productos 
 pueden interactuar entre sí, pero la interacción adecuada es 
 posible solo entre productos de la misma variante de hormigón. 

`interface Checkbox is`

    method paint()

class WinCheckbox implements Checkbox is
    method paint() is
Renderiza una casilla de verificación en estilo Windows.

`class MacCheckbox implements Checkbox is`

    method paint() is
Renderiza una casilla de verificación en estilo macOS.

El código de cliente funciona solo con fábricas y productos 
 a través de tipos abstractos: GUIFactory, Button y Checkbox. Esto 
 le permite pasar cualquier subclase de fábrica o producto al código 
 del cliente sin romperlo.

`class Application is`

     private field factory: GUIFactory
    private field button: Button
    constructor Application(factory: GUIFactory) is
        this.factory = factory
    method createUI() is
        this.button = factory.createButton()
    method paint() is
        button.paint()

La aplicación elige el tipo de fábrica según la 
 configuración actual o los ajustes del entorno y lo crea 
 en tiempo de ejecución (normalmente en la etapa de inicialización). 

`class ApplicationConfigurator is`

    method main() is
        config = readApplicationConfigFile()

        if (config.OS == "Windows") then
            factory = new WinFactory()
        else if (config.OS == "Mac") then
            factory = new MacFactory()
        else
            throw new Exception("Error! Unknown operating system.")

        Application app = new Application(factory)

### Bibliografía
https://refactoring.guru/design-patterns/abstract-factory