# Adapter
![](https://refactoring.guru/images/patterns/content/adapter/adapter-en.png)

**Adapter** pertenece al grupo de los patrones de diseño estructural, este patrón permite la colaboración de objetos con interfaces incompatibles.
## Problema
El patrón de adaptador funciona como un puente entre dos interfaces incompatibles. Este tipo de patrón de diseño viene bajo patrón estructural ya que este patrón combina la capacidad de dos interfaces independientes.

Este patrón involucra una sola clase que se encarga de unir funcionalidades de interfaces independientes o incompatibles. Un ejemplo de la vida real podría ser el caso de un lector de tarjetas que actúa como adaptador entre la tarjeta de memoria y una computadora portátil. Conecta la tarjeta de memoria al lector de tarjetas y el lector de tarjetas a la computadora portátil para que la tarjeta de memoria se pueda leer a través de la computadora portátil.
## Estructura
![](https://www.tutorialspoint.com/design_pattern/images/adapter_pattern_uml_diagram.jpg)
Tenemos una interfaz _MediaPlayer_ y una clase concreta _AudioPlayer_ que implementa la interfaz _MediaPlayer_ . AudioPlayer puede reproducir archivos de audio en formato mp3 de forma predeterminada.

Tenemos otra interfaz _AdvancedMediaPlayer_ y clases concretas que implementan la interfaz _AdvancedMediaPlayer_ . Estas clases pueden reproducir archivos en formato vlc y mp4.

Queremos que _AudioPlayer_ también reproduzca otros formatos. Para lograr esto, hemos creado una clase de adaptador MediaAdapter que implementa la interfaz _MediaPlayer_ y usa objetos _AdvancedMediaPlayer_ para reproducir el formato requerido.

_AudioPlayer_ usa la clase de adaptador _MediaAdapter_ pasándole el tipo de audio deseado sin conocer la clase real que puede reproducir el formato deseado. _AdapterPatternDemo_ , nuestra clase de demostración utilizará la clase _AudioPlayer_ para reproducir varios formatos.