# Estrategia
![](https://refactoring.guru/images/patterns/content/strategy/strategy.png)

Estrategia pertenece a los patrones de diseño de comportamiento, este patrón permite definir una familia de algoritmos, pone a cada uno de ellos en una clase separada y hacer que sus objetos sean intercambiables.
## Problema
Una de las estrategias dominantes de los diseños orientados a objetos es el principio "open-close"
La figura muestra cómo se logra de forma rutinaria: encapsular los detalles de la interfaz en una clase base y enterrar los detalles de la implementación en las clases derivadas. Los clientes pueden entonces acoplarse a una interfaz y no tener que experimentar el transtorno asociado con el cambio: ningún impacto cuando cambia el número de clases derivadas y ningún impacto cuando cambia la implementación de una clase derivada.
![](https://sourcemaking.com/files/v2/content/patterns/Strategy1.png)

Los clientes deberían preferir el "nivel adicional de direccionamiento indirecto" que ofrece una interfaz (o una clase base abstracta). La interfaz captura la abstracción (es decir, la "ficción útil") que el cliente desea ejercer, y las implementaciones de esa interfaz están efectivamente ocultas.
## Estructura
La entidad de interfaz podría representar una clase base abstracta o las expectativas de firma del método por parte del cliente. En el primer caso, la jerarquía de herencia representa un polimorfismo dinámico. En el último caso, la entidad Interfaz representa el código de plantilla en el cliente y la jerarquía de herencia representa el polimorfismo estático.
![](https://sourcemaking.com/files/v2/content/patterns/Strategy_.png)
## Ejemplo
En este ejemplo tenemos modos de transporte hacia un aeropuerto es un ejemplo de patrón Estrategia. 
Existen varias opciones, como conducir el propio automóvil, tomar un taxi, un servicio de transporte al aeropuerto, un autobús urbano o un servicio de limusina. Para algunos aeropuertos, el metro y los helicópteros también están disponibles como medio de transporte al aeropuerto. Cualquiera de estos modos de transporte llevará al viajero al aeropuerto, y se pueden usar indistintamente. El viajero debe elegir la estrategia en función de las compensaciones entre costo, conveniencia y tiempo.
![](https://sourcemaking.com/files/v2/content/patterns/Strategy_example1.png)

1. Definir la interfaz de una familia de algoritmos intercambiables
2. Enterrar detalles de implementación del algoritmo en clases derivadas
3. Las clases derivadas se pueden implementar utilizando el patrón de método de plantilla
4. Los clientes del algoritmo se acoplan estrictamente a la interfaz

`// 1. Define the interface of the algorithm`

`interface Strategy {`

    void solve();

`}`

`// 2. Bury implementation`

`@SuppressWarnings("ALL")`

`abstract class StrategySolution implements Strategy {`

    // 3. Template Method

    public void solve() {

        start();

        while (nextTry() && !isSolution()) {}

        stop();

    }

    abstract void start();
    abstract boolean nextTry();
    abstract boolean isSolution();
    abstract void stop();
`}`

`class FOO extends StrategySolution {`
    `private int state = 1;`

    protected void start() {
        System.out.print("Start  ");
    }

    protected void stop() {
        System.out.println("Stop");
    }

    protected boolean nextTry() {
        System.out.print("NextTry-" + state++ + "  ");
        return true;
    }

    protected boolean isSolution() {
        System.out.print("IsSolution-" + (state == 3) + "  ");
        return (state == 3);
    }
}

`// 2. Bury implementation`

`abstract class StrategySearch implements Strategy {`

    // 3. Template Method

    public void solve() {

        while (true) {
            preProcess();
            if (search()) {
                break;
           }

            postProcess();

        }
    }

    abstract void preProcess();
    abstract boolean search();
    abstract void postProcess();
`}`

`@SuppressWarnings("ALL")`

`class BAR extends StrategySearch {`

    `private int state = 1;`

    protected void preProcess()  {
        System.out.print("PreProcess  ");
    }

    protected void postProcess() {
        System.out.print("PostProcess  ");
    }

    protected boolean search() {
        System.out.print("Search-" + state++ + "  ");
        return state == 3 ? true : false;
    }
`}`

`// 4. Clients couple strictly to the interface`

`public class StrategyDemo {`

   `// client code here`

    private static void execute(Strategy strategy) {

        strategy.solve();

    }

    public static void main( String[] args ) {
        Strategy[] algorithms = {new FOO(), new BAR()};
        for (Strategy algorithm : algorithms) {
            execute(algorithm);
        }
    }
`}`

### Output
_start  nextTry-1  isSolution-false  nextTry-2  isSolution-true  stop_

_preProcess  search-1  postProcess  preProcess  search-2_

### Bibliografía
https://sourcemaking.com/design_patterns/strategy