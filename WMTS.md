**WMTS** (**W**eb **M**ap **T**ile **S**ervice) es un [estándar OGC](http://www.opengeospatial.org/standards/wmts) para servir información geográfica en forma de tiles pregenerados a unas resoluciones específicas. El API permite visualizar este tipo de capas. 

1.- Añadiéndolas en el constructor del mapa  
``` javascript
const mapajs = M.map({
    container: "map",
    layers: ["WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*EPSG:25830*PNOA"],
    center: [363063, 4150610],
    zoom: '4',
    controls: ['backgroundlayers'],
    projection: 'EPSG:3857*m',
  });
```

2.- Con el método correspondiente:  
``` javascript
const layer = new M.layer.WMTS({
    url: "http://www.ign.es/wmts/pnoa-ma",
    name: "OI.OrthoimageCoverage",
    matrixSet: "EPSG:25830",
    legend: "PNOA"
  },
  {
    format: 'image/png'
  });

  mapajs.addWMTS(layer);
```
3.- Con el método correspondiente y AddLayers:  
``` javascript
const ocupacionSuelo = new M.layer.WMTS({
    url: 'https://wmts-mapa-lidar.idee.es/lidar',
    name: 'EL.GridCoverageDSM',
    legend: 'Modelo Digital de Superficies LiDAR',
    matrixSet: 'GoogleMapsCompatible',
    visibility: true,
}, {});
  mapajs.addLayers(ocupacionSuelo );
```

Donde:  
* **url**: Url del servicio WMTS.
* **name**: Identifier de la Layer en el Capabilities del servicio.
* **matrixSet**: La matriz seleccionada de las definidas en el Capabilities del servicio.
* **legend**: Nombre que mostrará la capa en el árbol de contenido, si existe.
* **format**: Opcionalmente, el formato en el que solicitar la imagen
