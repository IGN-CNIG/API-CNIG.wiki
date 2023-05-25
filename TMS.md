Las capas **TMS** (Tile Map Service) son servicios de información geográfica en forma de *tiles* muy similares a las capas **XYZ**. El [protocolo TMS de OSGeo](https://wiki.osgeo.org/wiki/Tile_Map_Service_Specification) permite que los **tiles** usen índices numéricos y aporten metadatos para la configuración e investigación. Las capas TMS presentan la siguiente estructura:

```html
https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg
```
* {z} especifica el nivel de zoom.
* {x} el número de columna.
* {y} el número de fila.

Se pueden construir de varias maneras.

1.- Añadiéndolas en el constructor del mapa:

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

Ejemplo de uso para cargar mediante API-REST:
``` javascript  
https://componentes.cnig.es/api-core/?layers=TMS*Mapa%20r%C3%A1ster*https://tms-mapa-raster.ign.es/1.0.0/mapa-raster/{z}/{x}/{-y}.jpeg*true*false
```
``` javascript
https://componentes.cnig.es/api-core/?layers=TMS*TMSBaseIGN*[https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg](https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/%7Bz%7D%2F%7Bx%7D%2F%7B-y%7D.jpeg)*true*false
```

Parámetros:
* **1 (TMS)**: Tipo de capa.
* **2 (TMSBaseIGN)**: Identificador de la capa.
* **3 (https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/%7Bz%7D%2F%7Bx%7D%2F%7B-y%7D.jpeg)**: Url del servicio TMS (aquí habrá que codificar  los carácteres "{" y "}" para poder usar por url.
* **4 (true)**: Indica si la capa estará por defecto visible o no.
* **5 (false)**: Indica si la capa será transparente o no.


2.- O añadiéndolas con el método correspondiente:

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
* **name**: Identificador de la capa.
* **projection**: La proyección destino de la capa.
* **visibility**: Indica si la capa estará por defecto visible o no.
* **options**: Estas opciones se mandarán a la implementación de la capa.
  * opacity: Opacidad de capa, por defecto 1.
  * visibility: Define si la capa es visible o no. Verdadero por defecto.
  * displayInLayerSwitcher: Indica si la capa se muestra en el selector de capas.
  * opacity: Opacidad de capa, por defecto 1.
  * minZoom: Zoom mínimo aplicable a la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
* **vendorOptions**: Opciones para la biblioteca base. Ejemplo vendorOptions:
```javascript
import XYZSource from 'ol/source/XYZ';
{
 opacity: 0.1,
 source: new XYZSource({
   attributions: 'tms',
   ...
 })
}
```

Otros servicios TMS del IGN son:

```html
Servicio del Mapa: https://tms-mapa-raster.ign.es/1.0.0/mapa-raster/{z}/{x}/{-y}.jpeg
Servicio del PNOA: https://tms-pnoa-ma.ign.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg
```

### Ejemplos
**Servicio de teselas ráster**:  
https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/TMSraster01.html   
**Servicios ráster TMS y XYZ**:  
https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/TMSraster02.html 

