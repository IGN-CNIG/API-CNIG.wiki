Las **capas** en API-CNIG son los proveedores de información espacial que mostrarán en el mapa. Existen diversos formatos bajo los que ofrecer esas capas, y estos son los que acepta API-CNIG:

* **[Capas Raster](../wiki/Capas-raster)**

[WMS](../wiki/WMS), [WMTS](../wiki/WMTS), [TMS](../wiki/TMS), [XYZ](../wiki/XYZ), [OSM](../wiki/OSM) y [MBTiles](../wiki/MBTiles).

* **[Capas Vectoriales](../wiki/Capas-vectoriales)**

[WFS](../wiki/WFS), [KML](../wiki/KML), [GeoJSON](../wiki/GeoJSON), [MVT](../wiki/MVT), [Vector](../wiki/Vector), [XYZ](../wiki/XYZ), [OGCAPIFeatures](../wiki/OGCAPIFeatures) y [MBTilesVector](../wiki/MBTilesVector).

Existen varios métodos que permiten gestionar las capas de un mapa.  

``` javascript
// Acceder y eliminar las capas del mapa
var capas = mapajs.getLayers();
mapajs.removeLayers(layer1); // eliminar una o varias capas

// Capas específicas por tipo/filtro: WMS, WFS, KML, WMTS
var layersWMS = mapajs.getWMS({name:'batimetría'}); // capas WMS que cumplen el filtro
var layersWFS = mapajs.getWFS(); // todas las capas WFS

// Buscar las capas base, si hay alguna
var capasBase = mapajs.getBaseLayers(); // capas WMS o WMTS que sean base
```   