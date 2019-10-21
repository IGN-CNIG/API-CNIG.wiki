Las **capas** son para API-IGN la información espacial que mostrar en el mapa. Son de tipo **raster** cuando consisten en imágenes, formadas a su vez por un conjunto de pixeles, creadas generalmente por servidores de mapas externos al cliente en función de los parámetros que indiquemos. El cliente, por tanto, recibe una _representación_ de los datos geográficos, no los datos en sí. 

API-IGN soporta los siguientes tipos de capas raster:
  
[WMS](https://github.com/administradorcnig/APICore/wiki/WMS), [WMTS](https://github.com/administradorcnig/APICore/wiki/WMTS)

Existen varios métodos que permiten gestionar las capas de un mapa.  

``` javascript
// Acceder y eliminar las capas del mapa
const capas = mapajs.getLayers();
mapajs.removeLayers(layer1); // eliminar una capa 
mapajs.removeLayers([layer1, layer2, layer3]); // o varias capas

// Capas específicas por atributo: WMS, WFS, KML, WMTS
const layersWMS = mapajs.getWMS({name:'batimetría'}); // capas WMS que cumplen la condicion

// Buscar las capas base, si hay alguna
const capasBase = mapajs.getBaseLayers(); // capas WMS o WMTS que sean base
```  

 