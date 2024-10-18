**WMTS** (**W**eb **M**ap **T**ile **S**ervice) es un [estándar OGC](http://www.opengeospatial.org/standards/wmts) para servir información geográfica en forma de teselas pregeneradas a unas resoluciones específicas. La API-CNIG permite visualizar este tipo de servicios. 

1.- Añadiéndolas en el constructor del mapa. Ejemplo en modo cadena:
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

2.- Con el método correspondiente (addWMTS/addLayers). Ejemplo en modo objeto:  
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
``` javascript
const ocupacionSuelo = new M.layer.WMTS({
        url: 'https://wmts-mapa-lidar.idee.es/lidar',
        name: 'EL.GridCoverageDSM',
        legend: 'Modelo Digital de Superficies LiDAR',
        matrixSet: 'GoogleMapsCompatible',
    }, {
        visibility: true,
});
  mapajs.addLayers(ocupacionSuelo);
```

Donde:  
* **url**: Url del servicio WMTS.
* **name**: Identifier de la Layer en el Capabilities del servicio.
* **matrixSet**: La matriz seleccionada de las definidas en el Capabilities del servicio.
* **legend**: Nombre que mostrará la capa en el árbol de contenido, si existe.
* **transparent**: '_false_' si es una capa base, '_true_' en caso contrario. Parámetro obsoleto, se recomienda usar el parámetro **isBase**
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario. 
* **useCapabilities**: Define si se utilizará el capabilities para generar la capa.  
* **maxExtent**: Restringe la visibilidad de la capa a una extensión. 
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío. 
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).
 
* **options**: Estas opciones se mandarán a la implementación de la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
  * minZoom: Zoom mínimo aplicable a la capa.
  * minScale: Escala mínima.
  * maxScale: Escala máxima.
  * minResolution: Resolucción mínima.
  * maxResolution: Resolucción máxima.
  * format: Formato. El formato por defecto es png.
  * crossOrigin: Atributo crossOrigin para las imágenes cargadas.
  * visibility: Define si la capa es visible o no. Verdadero por defecto.
  * displayInLayerSwitcher: Indica si la capa se muestra en el selector de capas.
  * opacity: Opacidad de capa, por defecto 1.
* **vendorOptions**. Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad). Ejemplo vendorOptions:
```javascript
{
 opacity: 0.1
}
```

### Ejemplo completo de creación de capa WMTS:
```javascript

const layer = new M.layer.WMTS({
  url: "http://www.ign.es/wmts/pnoa-ma",
  name: "OI.OrthoimageCoverage",
  matrixSet: "EPSG:25830",
  legend: "PNOA"
}, {
  format: 'image/png' // formato de la imagen
}, {
  opacity: 0.5 // aplica opacidad a la capa
});
```

**Ejemplo funcional**
* [Utilización de servicio de visualización WMTS](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/Capas_WMTS.html)

