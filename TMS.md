Las capas **TMS** (Tile Map Service) son servicios de información geográfica en forma de *tiles* muy similares a las capas **XYZ**. El [protocolo TMS de OSGeo](https://wiki.osgeo.org/wiki/Tile_Map_Service_Specification) permite que los **tiles** usen índices numéricos y aporten metadatos para la configuración e investigación. Las capas TMS presentan la siguiente estructura:

```html
https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg
```
* {z} especifica el nivel de zoom.
* {x} el número de columna.
* {y} el número de fila.

Se pueden construir de varias maneras.

1.- Añadiéndolas en el constructor del mapa. Modo cadena:

```javascript
const mapa = M.map({
  container: 'map',
  getfeatureinfo: 'plain',
  projection: 'EPSG:3857*m',
  layers: ["TMS*TMSBaseIGN*https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg*true*false"],
  zoom: 7,
  center: [-491123.5838198825, 4868765.072772329],
});
```


2.- O añadiéndolas con el método correspondiente (addTMS/addLayers). Ejemplo en modo objeto:

```javascript
const tms = new M.layer.TMS({
  url: 'https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg',
  name: 'TMSBaseIGN',
  projection: 'EPSG:3857',
  visibility: true,
});
mapa.addTMS(tms);
```

Donde:

* **url**: Url del servicio TMS.   
* **maxZoom**: Zoom máximo aplicable a la capa.  
* **transparent**: Falso si es una capa base, verdadero en caso contrario.  
* **isBase**: '_true_' si es una capa base, '_false_' en caso contrario.  
* **maxExtent**: La medida en que restringe la visualización a una región específica, [x.min, y.min, x.max, y.max].
* **name**: Nombre de la capa. 
* **legend**: Indica el nombre que queremos que aparezca en el árbol de contenidos, si lo hay.  
* **visibility**: Indica si la capa estará por defecto visible o no.  
* **displayInLayerSwitcher**: Indica si la capa se muestra en el selector de capas.  
* **tileGridMaxZoom**: Zoom máximo de cuadrícula de mosaico.
* **tileSize**: Tamaño de la tesela. Por defecto 256.
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío. 
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).

* **options**: Estas opciones se mandarán a la implementación de la capa.
  * opacity: Opacidad de capa, por defecto 1.
  * minZoom: Zoom mínimo aplicable a la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
  * crossOrigin: Atributo crossOrigin para las imágenes cargadas.

* **vendorOptions**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad). Ejemplo vendorOptions:
```javascript
{
 opacity: 0.1,
}
```

### Ejemplo completo de creación de capa TMS:
```javascript
const layer = new M.layer.TMS({
  url: 'https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg',
  name: 'TMSBaseIGN',
  projection: 'EPSG:3857',
  visibility: true,
  transparent: true,
}, {
  displayInLayerSwitcher: false, // no muestra la capa en el TOC
  minZoom: 5 // zoom mínimo aplicable a la capa.
}, {
  opacity: 0.5 // aplica opacidad a la capa
});
```

Otros servicios TMS del IGN son:

```html
Servicio del Mapa: https://tms-mapa-raster.ign.es/1.0.0/mapa-raster/{z}/{x}/{-y}.jpeg
Servicio del PNOA: https://tms-pnoa-ma.ign.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg
```

**Ejemplos funcionales**
* [Servicio de teselas ráster](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/TMSraster01.html)
* [Servicios ráster TMS y XYZ](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/TMSraster02.html)

 

