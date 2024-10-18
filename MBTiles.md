**MBTiles** es una especificación para almacenar de forma muy optimizada conjuntos de imágenes (_tilesets_) usando una estructura de base de datos [SQLite](https://es.wikipedia.org/wiki/SQLite). Es decir, agrupa conjuntos de píxeles clasificados por sus coordenadas X Y Z utilizando para un zoom determinado únicamente aquellas imágenes correspondientes a las coordenadas dadas.

Algunos ejemplos de ficheros mbtiles se pueden encontrar [aqui](http://centrodedescargas.cnig.es/CentroDescargas/loadMapMovExt). 



Para visualizar capas MBTiles, se pueden:

1.- Añadir en el constructor del mapa, tanto en modo cadena como objeto:
```javascript
const mapa = M.map({
  container: "map",
  center: { x: -965497.2717184591, y: 4166095.580546307 },
  zoom: 5,
  controls: ['backgroundlayers'],
  layers: ["tipoCapa*nombreLeyenda*urlServicio*nombreCapa*Transparente*Visible*opacidad*maxZoomLevel*maxExtent*tileSize"] // Parametrización capas mbtiles**
});
```
**[Parametrización capa mbtiles](https://github.com/IGN-CNIG/API-CNIG/wiki/5.1.-Parametrizaci%C3%B3n-API-REST#:~:text=10*json*eyJwYXJhbWV0ZXJzIjpbeyJyYWRpdXMiOjUsImZpbGwiOnsiY29sb3IiOiJvcmFuZ2UiLCJvcGFjaXR5IjoiMC44In0sInN0cm9rZSI6eyJjb2xvciI6InJlZCIsIndpZHRoIjoxfX1dLCJkZXNlcmlhbGl6ZWRNZXRob2QiOiIoKHNlcmlhbGl6ZWRQYXJhbWV0ZXJzKSA9PiBNLnN0eWxlLlNpbXBsZS5kZXNlcmlhbGl6ZShzZXJpYWxpemVkUGFyYW1ldGVycywgJ00uc3R5bGUuUG9pbnQnKSkifQ%3D%3D-,Capa%20MBTiles,-tipoCapa%3A%20MBTiles)

2.- O añadiéndolas con el método correspondiente (addLayers/addMBTiles). Ejemplo:
```javascript
// Crear una capa MBTiles a partir de una url
const mbtile = new M.layer.MBTiles({
  name: 'mbtiles',
  legend: 'CapaMbtiles',
  url: './sierra_nieves.mbtiles',
});
mapa.addLayers(mbtile);
```

Donde:
* **name**: nombre de la capa.
* **url**: URL del fichero o servicio que genera la capa.
* **type**: tipo de capa.
* **maxZoomLevel**: zoom máximo aplicable para el cálculo de resoluciones.
* **transparent**: '_false_' si es una capa base, '_true_' en caso contrario. Parámetro obsoleto, se recomienda usar el parámetro **isBase**
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario. 
* **maxExtent**: restringe la visualización a una región específica.
* **legend**: indica el nombre que queremos que aparezca en el árbol de contenidos, si lo hay.
* **tileLoadFunction**: función de carga de la tesela.
* **source**: fuente de la capa.
* **tileSize**: tamaño de la tesela.
* **visibility**: indica si la capa es visible o no.
* **opacity**: opacidad de la capa.
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío. 
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).

* **options**: estas opciones se mandarán a la implementación de la capa.
  * displayInLayerSwitcher: indica si la capa se muestra en el selector de capas.
  * minZoom: Zoom mínimo aplicable a la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
  * crossOrigin: Atributo crossOrigin para las imágenes cargadas.
* **vendorOptions**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad). Ejemplo vendorOptions:
```javascript
{
 opacity: 0.1, // Cambia la opacidad de la capa
}
```

### Ejemplo completo de creación de capa MBTiles:
```javascript
const mbtile = new M.layer.MBTiles({
  name: 'mbtiles',
  legend: 'Capa',
  url: './sierra_nieves.mbtiles',
  maxExtent:[-490127.1339197371,4854792.602063361,-483825.8564004779,4859230.727018169]
},{
  displayInLayerSwitcher: false // no muestra la capa en el TOC
},{
  opacity: 0.5 // aplica opacidad a la capa
});
```


**Ejemplo de uso del parámetro tileLoadFunction:**

Este ejemplo hace uso de una función personalizada para la carga de los _tiles_ recibiendo las coordenadas x,y,z y devolviendo una promesa con la imagen en base64 o la URL de dicha imagen para esas coordenadas.
```javascript
const mbtile = new M.layer.MBTiles({
  name: 'mbtilesLoadFunction',
  legend: 'Capa personalizada MBTiles',
  tileLoadFunction: (z, x, y) => {
    return new Promise((resolve) => {
      if (z > 4) {
        resolve('https://cdn-icons-png.flaticon.com/512/4616/4616040.png');
      } else {
        resolve('https://cdn.icon-icons.com/icons2/2444/PNG/512/location_map_pin_direction_icon_148665.png');
      }
    });
  },
});
mapa.addLayers(mbtile);
```