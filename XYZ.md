Las **capas XYZ** son servicios de información geográfica en forma de *tiles*. Cada *tile* representa una combinación de tres parámetros. Las capas XYZ presentan la siguiente estructura https://rts.larioja.org/mapa-base/rioja/{z}/{x}/{y}.png . **{z}** especifica el nivel de zoom, **{x}** el número de columna e **{y}** el número de fila. Se pueden construir de varias maneras:

1.- Añadiéndolas en el constructor del mapa:

```javascript
const mapa = M.map({
  container: 'map',
  getfeatureinfo: 'plain',
  projection: 'EPSG:3857*m',
  layers: ["XYZ*XYZLaRioja*https://rts.larioja.org/mapa-base/rioja/{z}/{x}/{y}.png*true*true"],
  zoom: 7,
  center: [-491123.5838198825, 4868765.072772329],
});
```

2.- Con el método correspondiente:

```javascript
const xyz = new M.layer.XYZ({
  url: 'https://rts.larioja.org/mapa-base/rioja/{z}/{x}/{y}.png',
  name: 'XYZLaRioja',
  projection: 'EPSG:3857',
  visibility: true,
});
mapa.addXYZ(xyz);
```

Donde:

**url**: URL del servicio XYZ.
**name**: Identificador de la capa.
**projection**: La proyección destino de la capa.
**visibility**: Indica si la capa estará por defecto visible o no.