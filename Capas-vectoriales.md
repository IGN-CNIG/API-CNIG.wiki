A diferencia de las capas raster, donde el cliente recibe una imagen de la misma generada por el servidor de mapas, las capas vectoriales se descargan al cliente, y éste es el que las representa. Mapea soporta los siguientes tipos de capas vectoriales:  

[WFS](https://github.com/administradorcnig/APICore/wiki/WFS), [GeoJSON](https://github.com/administradorcnig/APICore/wiki/GeoJSON), [KML](https://github.com/administradorcnig/APICore/wiki/KML)  

El cliente dispone de los elementos geográficos o **features** que forman la capa, y de cada uno de ellos posee a su vez todos sus atributos, tanto su geometría como los campos alfanuméricos.  

Algunos métodos comunes a todas las capas vectoriales:  
``` javascript
// Añadir/Eliminar features
capaVectorial.addFeatures([feat1,feat2]);
capaVectorial.removeFeatures([feat1,feat2]);
// Array con los elementos de la capa
var elementos = capaVectorial.getFeatures();
// Obtener la extension de los features
var bbox = capaVectorial.getFeaturesExtent();
// O eliminarlos todos
capaVectorial.clear();

``` 
En la sección [features](https://github.com/administradorcnig/APICore/wiki/features) puede obtener más información relativa a este tipo de capas.  
    
doc API: [M.layer.Vector](http://mapea4-sigc.juntadeandalucia.es/doc/M.layer.Vector.html)