La API se encuentra disponible en la URL:
[https://componentes.cnig.es/api-core/](https://componentes.cnig.es/api-core/)

El núcleo de la API cuenta con una serie de [controles básicos](https://componentes.cnig.es/api-core/api/actions/controls). Este núcleo o CORE se extiende a partir de diferentes [plugins](https://componentes.cnig.es/api-core/api/actions/plugins).

A continuación se muestran algunos ejemplos construidos con la API REST y con la API JavaScript

**API REST**
* [Visualizador básico sin plugins añadidos](https://componentes.cnig.es/api-core/?controls=panzoom,scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m) 
* [Visualizador con plugins y capas](https://componentes.cnig.es/api-core/?controls=panzoom,scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m&plugins=vectors,measurebar,overviewmap&layers=WMTS*http://wmts-mapa-lidar.idee.es/lidar*EL.GridCoverageDSM*GoogleMapsCompatible*Modelo%20Digital%20de%20Superficies%20LiDAR*true*image/png*true*true*true,WMTS*https://www.ign.es/wmts/ign-base?*IGNBaseTodo*GoogleMapsCompatible*IGNBaseTodo*false*image/png*true*true*true,WMS*Limite%20administrativo*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeBoundary*true*false**1.1.1*true*true*true,WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true,KML*Delegaciones*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false*false*true&sharemap=https://componentes.cnig.es/api-core/*BR)

* [Parametrización Visualizadores](https://github.com/administradorcnig/api.API-CNIG/wiki/Parametrizaci%C3%B3n-Visualizadores). 
Es posible parametrizar los visualizadores desarrollados con la API-CNIG indicando mediante coordenadas una localización y nivel de zoom.

**API JavaScript**:

* [Visualizador](https://componentes.cnig.es/api-core/backimglayer.jsp)
* [Vectorial KML](https://componentes.cnig.es/api-core/visor.jsp)
* [Visualizador en Geográficas](https://componentes.cnig.es/api-core/WebSemantica.jsp)
