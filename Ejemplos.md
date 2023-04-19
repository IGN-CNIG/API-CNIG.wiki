La API se encuentra disponible en la URL:
[https://componentes.cnig.es/api-core/](https://componentes.cnig.es/api-core/).

El núcleo o CORE de la API cuenta con una serie de [controles básicos](https://github.com/IGN-CNIG/API-CNIG/wiki/Controles-b%C3%A1sicos). Este núcleo se extiende mediante diferentes [plugins](https://github.com/IGN-CNIG/API-CNIG/wiki/Plugins).

A continuación se muestran algunos ejemplos construidos con la API REST y con la API JavaScript:

###  **API REST**

* Ejemplo 1: [Visualizador con controles, centrado, zoom y proyección específica](https://componentes.cnig.es/api-core/?controls=panzoom,scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m) 

    Consta de:
    > * Lista de controles para añadir al mapa: panzoom,scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers
    > - Centrado en el mapa: center=-118114.81174504594,4397718.761898104
    > - Zoom para aplicar a la vista del mapa: zoom=6
    > - Proyección del mapa: projection=EPSG:3857*m



* Ejemplo 2: [Visualizador con plugins, controles, centrado, zoom, proyección específica y capas](https://componentes.cnig.es/api-core/?controls=panzoom,scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m&plugins=vectors,measurebar,overviewmap&layers=WMTS*http://wmts-mapa-lidar.idee.es/lidar*EL.GridCoverageDSM*GoogleMapsCompatible*Modelo%20Digital%20de%20Superficies%20LiDAR*true*image/png*true*true*true,WMTS*https://www.ign.es/wmts/ign-base?*IGNBaseTodo*GoogleMapsCompatible*IGNBaseTodo*false*image/png*true*true*true,WMS*Limite%20administrativo*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeBoundary*true*false**1.1.1*true*true*true,WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true,KML*Delegaciones*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false*false*true&sharemap=https://componentes.cnig.es/api-core/*BR)

    Consta de:
    > * Lista de controles para añadir al mapa: panzoom,scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers
    > - Centrado en el mapa: center=-118114.81174504594,4397718.761898104
    > - Zoom para aplicar a la vista del mapa: zoom=6
    > - Proyección del mapa: projection=EPSG:3857*m
    > - Lista de plugins para añadir al mapa: plugins=vectors,measurebar,overviewmap
    > - Listado de capas para añadir al mapa: layers=WMTS*http://wmts-mapa-lidar.idee.es/lidar*EL.GridCoverageDSM*GoogleMapsCompatible*Modelo%20Digital%20de%20Superficies%20LiDAR*true*image/png*true*true*true,WMTS*https://www.ign.es/wmts/ign-base?*IGNBaseTodo*GoogleMapsCompatible*IGNBaseTodo*false*image/png*true*true*true,WMS*Limite%20administrativo*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeBoundary*true*false**1.1.1*true*true*true,WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true,KML*Delegaciones*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false*false*true
    > - Plugin sharemap: sharemap=https://componentes.cnig.es/api-core/*BR


* Ejemplo 3: [Parametrización Visualizadores](https://www.ign.es/iberpix/visor/?zoom=14&srs=EPSG:4326&center=-7.1,38.68)

    Es posible parametrizar los visualizadores desarrollados con la API-CNIG indicando mediante coordenadas una localización y nivel de zoom.
[Más información](https://github.com/IGN-CNIG/API-CNIG/wiki/Parametrizaci%C3%B3n-Visualizadores). 

    Consta de:
    > * Zoom predefinido: zoom=14
    > * Proyección predefinida: srs=EPSG:4326
    > * Centro predefinido: center=-7.1,38.68


### **API JavaScript**

* Ejemplo 1: [Visualizador con plugins, zoom, maxZoom y minZoom específicos](https://componentes.cnig.es/api-core/backimglayer.jsp)

El visualizador de ejemplo que consta de:
> * Plugin BackImgLayer: new M.plugin.BackImgLayer({...});
> * Plugin ShareMap: M.plugin.ShareMap({...});
> * Mapa con las siguientes características: zoom 5, maxZoom 20, minZoom 4 Y center:[-467062.8225, 4683459.6216]

* Ejemplo 2: [Visualizador con capa KML, WMTS y WMS, controles y plugins](https://componentes.cnig.es/api-core/visor.jsp)

El visualizador de ejemplo que consta de:
> * Varios plugins: ignsearch, attributions, sharemap...
> * Varios controles: panzoom, scale, scaleline...
> * Varias capas WMS, WMTS y KML

* Ejemplo3: [Visualizador en Geográficas](https://componentes.cnig.es/api-core/WebSemantica.jsp): contiene controles, plugins, capas y características específicas del mapa.
