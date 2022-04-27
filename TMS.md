Las capas **TMS** (Tile Map Service) son servicios de información geográfica en forma de *tiles* muy similares a las capas **XYZ**. El [protocolo TMS de OSGeo](https://wiki.osgeo.org/wiki/Tile_Map_Service_Specification) permite que los **tiles** usen índices numéricos y aporten metadatos para la configuración e investigación. Las capas TMS presentan la siguiente estructura:

```html
https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg
```
* {z} especifica el nivel de zoom.
* {x} el número de columna.
* {y} el número de fila.

Se pueden construir de varias maneras.

Añadiéndolas en el constructor del mapa:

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

Con el método correspondiente:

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

Otros servicios TMS del IGN son:

```html
Servicio del Mapa: https://tms-mapa-raster.ign.es/1.0.0/mapa-raster/{z}/{x}/{-y}.jpeg
Servicio del PNOA: https://tms-pnoa-ma.ign.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg
```



