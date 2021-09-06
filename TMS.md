Las capas **TMS** (Tile Map Service) son servicios de información geográfica en forma de *tiles* muy similares a las capas **XYZ**. El [protocolo TMS de OSGeo](https://wiki.osgeo.org/wiki/Tile_Map_Service_Specification) permite que los **tiles** usen índices numéricos y aporten metadatos para la configuración e investigación. Las capas TMS presentan la siguiente estructura:

```html
https://www.ign.es/web/catalogo-cartoteca/resources/webmaps/data/cresques/{z}/{x}/{y}.jpg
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
  layers: ["TMS*TMSCresques*https://www.ign.es/web/catalogo-cartoteca/resources/webmaps/data/cresques/{z}/{x}/{y}.jpg*true*true"],
  zoom: 7,
  center: [-491123.5838198825, 4868765.072772329],
});
```

Con el método correspondiente:

```javascript
const tms = new M.layer.TMS({
  url: 'https://www.ign.es/web/catalogo-cartoteca/resources/webmaps/data/cresques/{z}/{x}/{y}.jpg',
  name: 'TMSCresques',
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
