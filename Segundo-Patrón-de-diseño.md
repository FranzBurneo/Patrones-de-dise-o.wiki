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
## Interfaces
### _MediaPlayer.java_
`public interface MediaPlayer {`

   `public void play(String audioType, String fileName);`

`}`
### _AdvancedMediaPlayer.java_
`public interface AdvancedMediaPlayer {`

   `public void playVlc(String fileName);`

   `public void playMp4(String fileName);`

`}`
## Clases implementando _AdvancedMediaPlayer_
### _VlcPlayer.java_
`public class VlcPlayer implements AdvancedMediaPlayer{`

   `@Override`

   `public void playVlc(String fileName) {`

      `System.out.println("Playing vlc file. Name: "+ fileName);
		`
   `}`

   `@Override`

   `public void playMp4(String fileName) {`

      `//do nothing`

   `}`

`}`
### _Mp4Player.java_
`public class Mp4Player implements AdvancedMediaPlayer{`

   `@Override`

   `public void playVlc(String fileName) {`

      `//do nothing`

   `}`

   `@Override`

   `public void playMp4(String fileName) {`

      `System.out.println("Playing mp4 file. Name: "+ fileName);		`
   `}`

`}`
## Clase implementando _MediaPlayer_
### _MediaAdapter.java_
`public class MediaAdapter implements MediaPlayer {`

   `AdvancedMediaPlayer advancedMusicPlayer;`

   `public MediaAdapter(String audioType){`
   
      if(audioType.equalsIgnoreCase("vlc") ){
         advancedMusicPlayer = new VlcPlayer();			`
         
      }else if (audioType.equalsIgnoreCase("mp4")){
         advancedMusicPlayer = new Mp4Player();
      }	
   `}`

   `@Override`
   `public void play(String audioType, String fileName) {`
   
      if(audioType.equalsIgnoreCase("vlc")){
         advancedMusicPlayer.playVlc(fileName);
      }
      else if(audioType.equalsIgnoreCase("mp4")){
         advancedMusicPlayer.playMp4(fileName);
      }
`   }`
`}`
## Clase implementado _MediaPlayer_
### AudioPlayer.java_
`public class AudioPlayer implements MediaPlayer {`
   `MediaAdapter mediaAdapter; `

   `@Override`
  
 `public void play(String audioType, String fileName) {		`

      //inbuilt support to play mp3 music files
      if(audioType.equalsIgnoreCase("mp3")){
         System.out.println("Playing mp3 file. Name: " + fileName);			`
      } 
      
      //mediaAdapter is providing support to play other file formats
      else if(audioType.equalsIgnoreCase("vlc") || audioType.equalsIgnoreCase("mp4")){
         mediaAdapter = new MediaAdapter(audioType);
         mediaAdapter.play(audioType, fileName);
      }
      
      else{
         System.out.println("Invalid media. " + audioType + " format not supported");`
      }
   `}   `
`}`
## AudioPlayer utilizado para producir diferentes formatos de audio
### _AdapterPatternDemo.java_
`public class AdapterPatternDemo {`

   `public static void main(String[] args) {`

      AudioPlayer audioPlayer = new AudioPlayer();

      audioPlayer.play("mp3", "beyond the horizon.mp3");
      audioPlayer.play("mp4", "alone.mp4");
      audioPlayer.play("vlc", "far far away.vlc");
      audioPlayer.play("avi", "mind me.avi");
   `}`
`}`
## Verificar la salida
### _output_
_Playing mp3 file. Name: beyond the horizon.mp3_

_Playing mp4 file. Name: alone.mp4_

_Playing vlc file. Name: far far away.vlc_

_Invalid media. avi format not supported_

### Bibliografía
https://www.tutorialspoint.com/design_pattern/adapter_pattern.htm
