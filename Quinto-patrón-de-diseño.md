# Flyweight
![](https://refactoring.guru/images/patterns/content/flyweight/flyweight.png)

Flyweight pertenece a los patrones de diseño estructural, este patrón permite colocar más objetos en la RAM disponible, esto se hace compartiendo partes comunes de estado entre varios objetos en lugar de mantener todos los datos en cada objeto. Además utiliza la estrategia de Motif GUI de reemplazar widgets pesados con dispositivos livianos.
## Problema
Diseñar los objetos hasta los niveles más bajos de "granularity" del sistema proporciona una flexibilidad óptima, pero como resultado nos devuelve un muy alto precio en términos de rendimiento y uso de memoria
## Usabilidad
Este patrón utiliza el uso compartido para admitir una gran cantidad de objetos de manera eficiente. Esta ventaja la hace uso los navegadores web modernos, debido a que utilizan esta técnica para cargar las mismas imágenes más de una vez. Cuando el navegador carga una página, recorre todas las imágenes de esa página. El navegador carga todas las imágenes nuevas de Internet y las coloca en el caché interno. Para las imágenes ya cargadas, se crea un objeto de Flyweight el cual tiene algunos datos únicos como la posición en la página, pero todo lo demás está referenciado al almacenado en caché.

![](https://sourcemaking.com/files/v2/content/patterns/Flyweight_example1.png)
## Estructura
Los Flyweight se alamacenan en el repositorio de un Factory. El cliente no crea los Flyweights pero los solicita a Factory. Cada Flyweight no se puede sostener por sí solo. Cualquier atributo que hace imposible compartirlo debe ser proporcionado por el cliente siempre que se haga una solicitud de Flyweight. Si el contexto se presta a una "economy of scale" (el cliente puede calcular o buscar los atributos necesarios), entonces el patrón Flyweight ofrece el aplacamiento adecuado.

### Bibliografía 
https://sourcemaking.com/design_patterns/flyweight