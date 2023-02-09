La API-CNIG permite visualizar la capa de [Open Street Map](https://www.openstreetmap.org/), para esto se tiene que pasar "OSM" como valor del parámetro "layers". Al hacerlo, se añadirá automáticamente al mapa un mensaje de atribución, tal como [requiere legalmente su uso](https://www.openstreetmap.org/copyright):

```JavaScript
const map = M.map({
  container: 'mapjs',
  layers: ['OSM'],
});
```
Aunque se reproyecta automáticamente a cualquier otro, se recomienda usar el sistema de referencia espacial EPSG:3857, [usado por OSM](http://openstreetmapdata.com/info/projections).

```JavaScript
const map = M.map({
  container: 'mapjs',
  layers: ['OSM'],
  projection: "EPSG:3857*m"
});
```