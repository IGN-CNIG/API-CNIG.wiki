La API-CNIG permite visualizar la capa de [Open Street Map](https://www.openstreetmap.org/), para esto se tiene que pasar "OSM" como valor del parámetro "layers":
```JavaScript
const map = M.map({
  container: 'mapjs',
  layers: ['OSM'],
});
```