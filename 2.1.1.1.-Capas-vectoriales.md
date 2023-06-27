
## ¿Qué es una capa vectorial?  
En un modelo de datos vectorial se recogen las características de los fenómenos de la realidad mediante entidades geométricas que definen sus límites. Según el fenómeno que se trate  se utilizarán puntos, líneas o polígonos para representarlos, codificandolos explícitamente mediante las coordenadas de los puntos o vértices que forman los segmentos de líneas y polígonos.

A diferencia de las capas ráster, donde el cliente recibe una imagen o parte ella generada por el servidor de mapas, las capas vectoriales se descargan en el cliente, y éste es el que las representa. La API soporta los siguientes tipos de capas vectoriales:  

* [Vector](../wiki/Vector).
* [WFS](../wiki/WFS).
* [GeoJSON](../wiki/GeoJSON).
* [KML](../wiki/KML).
* [MVT](../wiki/MVT).  
* [OGCAPIFeatures](../wiki/OGCAPIFeatures). 
* [MBTilesVector](../wiki/MBTilesVector). 

##  ¿De qué se compone? 
El cliente dispone de los elementos geográficos o **features** que forman la capa, y de cada de los elementos que lo compoenen poseen los atributos, propiedades, geometría así cualquier otro campo alfanumérico.  

##  ¿Qué es un feature?
Un _feature_ o objeto geográfico es una entidad geográfica que se representa en un sistema de información geográfica (SIG) y que puede ser visualizada y analizada en un mapa. 

Cada _feature_ está compuesto por un conjunto de atributos, que son las características que describen al objeto geográfico. Por ejemplo, un _feature_ que representa un edificio puede tener atributos como su altura, su área, su uso, su fecha de construcción, etc.

Los _features_ son representados en un SIG por medio de geometrías, que describen su forma y posición en el mapa. Las geometrías pueden ser de diferentes tipos, como puntos, líneas o polígonos, y se utilizan para representar los diferentes objetos geográficos de manera precisa y detallada.

Algunos métodos comunes a todas las capas vectoriales:  
``` javascript
// Creamos feature
const feature = new Feature("feature1", {
  "type": "Feature",
  "properties": {},
  "geometry": {
    "type": "Point",
    "coordinates": [
      -5.5810546875,
      36.19995805932895
    ]
  }
});

// Añadir features
capaVectorial.addFeatures([feature]);
// Eliminar features
capaVectorial.removeFeatures([feature]);
// Obtener los features de una capa
const elementos = capaVectorial.getFeatures();
// Obtener la extension de los features de una capa
const bbox = capaVectorial.getFeaturesExtent();
// O eliminarlos todos los features
capaVectorial.clear();

``` 
En la sección [features](../wiki/features) puede obtener más información relativa a este tipo de capas. 

## Ejemplos
[**Servicio vectorial WFS**](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/WFS01.html)  
[**Estilo aleatorio a capa vectorial WFS**](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/estiloAleatorio01.html)  
[**Fichero vectorial GeoJSON**](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/GeoJSON01.html)  
[**Personalizar popup al consultar capa**](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/popupPersonalizado01.html)  
[**Servicio teselado vectorial**](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/MVT01.html)  