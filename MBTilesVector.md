**MBTilesVector** es una especificación para almacenar de forma optimizada datos en forma de puntos líneas y polígonos usando una estructura de base de datos [SQLite](https://es.wikipedia.org/wiki/SQLite). Es decir, agrupa estos datos clasificándolos por sus coordenadas X Y Z y utilizando para un zoom determinado únicamente los correspondientes a las coordenadas dadas.

Para visualizar capas MBTilesVector, se pueden:

1.- Añadir en el constructor del mapa, tanto en modo cadena como objeto:
```javascript
const mapa = M.map({
  container: "map",
  center: { x: -965497.2717184591, y: 4166095.580546307 },
  zoom: 5,
  controls: ['backgroundlayers'],
  layers: ["MBTilesVector*Capa*url*Capa*true**eyJwYXJhbWV0ZXJzIjpbeyJyYWRpdXMiOjUsImZpbGwiOnsiY29sb3IiOiJvcmFuZ2UiLCJvcGFjaXR5IjoiMC44In0sInN0cm9rZSI6eyJjb2xvciI6InJlZCIsIndpZHRoIjoxfX1dLCJkZXNlcmlhbGl6ZWRNZXRob2QiOiIoKHNlcmlhbGl6ZWRQYXJhbWV0ZXJzKSA9PiBNLnN0eWxlLlNpbXBsZS5kZXNlcmlhbGl6ZShzZXJpYWxpemVkUGFyYW1ldGVycywgJ00uc3R5bGUuUG9pbnQnKSkifQ=="]
});
```

Siendo el formato de la cadena:
```javascript
MBTilesVector*legend*url*name*visibility*tileSize*style
```

2.- O añadiéndolas con el método correspondiente (addLayers o addMBTilesVector):
```javascript
/* 
  Crear una capa MBTilesVector cambiando el estilo de los puntos
  por el especificado en el parámetro style.
*/
const mbtilevector = new M.layer.MBTilesVector(
  {
    name: 'mbtilesvector',
    legend: 'Capa',
    url: '<url de la capa>',
  },
  {
    style: {
      point: {
        fill: {
          color: '#fff',
          opacity: 0.6,
        },
        stroke: {
          color: '#827ec5',
          width: 2,
        },
        radius: 5,
      }
    }
  }
);
mapa.addLayers(mbtilevector);
```

Donde:
* **name**: nombre de la capa.
* **url**: URL del servicio que genera la capa.
* **type**: tipo de la capa.
* **maxExtent**: restringe la visualización a una región específica.
* **legend**: nombre que aparece en el árbol de contenidos.
* **tileLoadFunction**: función de carga de la tesela vectorial.
* **source**: fuente de la capa.
* **tileSize**: tamaño de la tesela.
* **visibility**: indica si la capa es visible o no.
* **infoEventType**: _Opcional_ Parametriza el método de activación del popup para obtener la información de una feature ('click' / 'hover'), por defecto 'click'.
* **extract**: opcional, activa la consulta por click en el objeto geográfico, por defecto falso.
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío. 
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).

* **options**: estas opciones se mandarán a la implementación de la capa.
  * opacity: opacidad de la capa.
  * style: estilo de la capa.
  * predefinedStyles: Estilos predefinidos para la capa, aparecen en el selector de capas "LayerSwitcher" para cambiar el estilo de la capa.
  * displayInLayerSwitcher: indica si la capa se muestra en el selector de capas.
  * minZoom: Zoom mínimo aplicable a la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
* **vendorOptions**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad). Ejemplo vendorOptions:
```javascript
{
 opacity: 0.1,
}
```

### Ejemplo completo de creación de capa MBTilesVector:
```javascript
const mbtilevector = new M.layer.MBTilesVector(
  {
    name: 'mbtilesvector',
    legend: 'Capa',
    url: '<url de la capa>',
    maxExtent:[-541472.2966587595,4905925.103840003,-248565.6042699641,5072252.0773885455]
  },
  { 
    displayInLayerSwitcher: false, // no muestra la capa en el TOC
  // aplica un estilo a la capa    
    style: {
      point: {
        fill: {
          color: '#fff',
          opacity: 0.6,
        },
        stroke: {
          color: '#827ec5',
          width: 2,
        },
        radius: 5,
      }
    }
  },
  {
    opacity: 0.5 // aplica opacidad a la capa
  }
);
mapa.addLayers(mbtilevector);
```

**Ejemplo de uso del parámetro tileLoadFunction:**

Este ejemplo hace uso de una función personalizada para la carga de los _tiles_ recibiendo las coordenadas x,y,z y devolviendo una promesa con el dato .pbf para esas coordenadas.
```javascript
const mbtileVector = new M.layer.MBTilesVector({
  name: 'mbtilesvector',
  legend: 'Capa personalizada MBTilesVector',
  tileLoadFunction: (z, x, y) => {
    return new Promise((resolve) => {
      fetch(`https://ahocevar.com/geoserver/gwc/service/tms/1.0.0/ne:ne_10m_admin_0_countries@EPSG%3A900913@pbf/${z}/${x}/${y}.pbf`).then((response) => {
        resolve(response.arrayBuffer());
      });
    });
  },
});
mapa.addLayers(mbtileVector);
```

Ejemplos: 
- [Utilización de mbtiles vector](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/Capas_mbtilesvector.html)