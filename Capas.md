Las **capas** en API-CNIG son los proveedores de información espacial que mostrarán en el mapa. Existen diversos formatos bajo los que ofrecer esas capas, y estos son los que acepta API-CNIG:

* **[Capas Raster](../wiki/Capas-raster)**

[WMS](../wiki/WMS), [WMTS](../wiki/WMTS), [TMS](../wiki/TMS), [XYZ](../wiki/XYZ), [OSM](../wiki/OSM) y [MBTiles](../wiki/MBTiles).

* **[Capas Vectoriales](../wiki/Capas-vectoriales)**

[WFS](../wiki/WFS), [KML](../wiki/KML), [GeoJSON](../wiki/GeoJSON), [MVT](../wiki/MVT), [Vector](../wiki/Vector), [XYZ](../wiki/XYZ), [OGCAPIFeatures](../wiki/OGCAPIFeatures) y [MBTilesVector](../wiki/MBTilesVector).

Existen varios métodos que permiten gestionar las capas de un mapa.  

``` javascript
// Acceder a las capas añadidas al mapa
const capas = mapajs.getLayers();
// Eliminar una capa
mapajs.removeLayers(capas[0]);
// Eliminar todas las capas
mapajs.removeLayers(capas);

// Capas específicas por tipo/filtro
// Ejemplo para obtener la capa de tipo WMS con nombre batimetría
const layersWMS = mapajs.getWMS({name:'batimetría'});
// Ejemplo para obtener las capas de tipo WFS
const layersWFS = mapajs.getWFS();

// Buscar las capas base, si hay alguna
const capasBase = mapajs.getBaseLayers(); 
```   