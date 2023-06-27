La API se encuentra disponible en la URL:
[https://componentes.cnig.es/api-core/](https://componentes.cnig.es/api-core/).

El núcleo o CORE de la API cuenta con una serie de [controles básicos](https://github.com/IGN-CNIG/API-CNIG/wiki/2.2.-Controles-básicos-y-opciones). Este núcleo se extiende mediante diferentes [plugins](https://github.com/IGN-CNIG/API-CNIG/wiki/2.3.-Plugins).

Disponemos de una galería de ejemplos en: https://plataforma.idee.es/resources/GaleriaEjemplos_APICNIG/.

###  **API REST**

A continuación se muestran algunos ejemplos construidos con la API REST: 

* Ejemplo 1: [Visualizador básico con controles y opciones](https://componentes.cnig.es/api-core/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m) 

    ```https://componentes.cnig.es/api-core/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m```

    Parámetros:
    > - [Controles](https://github.com/IGN-CNIG/API-CNIG/wiki/Controles-b%C3%A1sicos): [panzoom](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Panzoom), [scale](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Scale), [scaleline](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Scaleline), [panzoombar](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Panzoombar), [location](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Location), [getfeatureinfo](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Getfeatureinfo), [rotate](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Rotate), [backgroundlayers](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Backgroundlayers)
    > - [Opciones](https://github.com/IGN-CNIG/API-CNIG/wiki/Opciones): 
    >     + center=-118114.81174504594,4397718.761898104
    >     + zoom=6
    >     + projection=EPSG:3857*m



* Ejemplo 2: [Visualizador con controles, opciones, plugins y capas](https://componentes.cnig.es/api-core/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m&plugins=vectors,measurebar,overviewmap&layers=WMTS*http://wmts-mapa-lidar.idee.es/lidar*EL.GridCoverageDSM*GoogleMapsCompatible*Modelo%20Digital%20de%20Superficies%20LiDAR*true*image/png*true*true*true,WMTS*https://www.ign.es/wmts/ign-base?*IGNBaseTodo*GoogleMapsCompatible*IGNBaseTodo*false*image/png*true*true*true,WMS*Limite%20administrativo*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeBoundary*true*false**1.1.1*true*true*true,WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true,KML*Delegaciones*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false*false*true&sharemap=https://componentes.cnig.es/api-core/*BR)


    ```https://componentes.cnig.es/api-core/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m&plugins=vectors,measurebar,overviewmap&layers=WMTS*http://wmts-mapa-lidar.idee.es/lidar*EL.GridCoverageDSM*GoogleMapsCompatible*Modelo%20Digital%20de%20Superficies%20LiDAR*true*image/png*true*true*true,WMTS*https://www.ign.es/wmts/ign-base?*IGNBaseTodo*GoogleMapsCompatible*IGNBaseTodo*false*image/png*true*true*true,WMS*Limite%20administrativo*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeBoundary*true*false**1.1.1*true*true*true,WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true,KML*Delegaciones*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false*false*true&sharemap=https://componentes.cnig.es/api-core/*BR```

    Parámetros:
    > - [Controles](https://github.com/IGN-CNIG/API-CNIG/wiki/Controles-b%C3%A1sicos): [panzoom](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Panzoom), [scale](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Scale), [scaleline](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Scaleline), [panzoombar](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Panzoombar), [location](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Location), [getfeatureinfo](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Getfeatureinfo), [rotate](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Rotate), [backgroundlayers](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Backgroundlayers)
    > - [Opciones](https://github.com/IGN-CNIG/API-CNIG/wiki/Opciones): 
    >     + center=-118114.81174504594,4397718.761898104
    >     + zoom=6
    >     + projection=EPSG:3857*m    
    > - [Plugins](https://github.com/IGN-CNIG/API-CNIG/wiki/Plugins): [vectors](https://github.com/IGN-CNIG/API-CNIG/wiki/Plugins), [measurebar](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/measurebar/README.md), [overviewmap](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/overviewmap/README.md) y [sharemap](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/sharemap/README.md) (sharemap=https://componentes.cnig.es/api-core/*BR).
    > - Capas: 
    >     + <pre>WMTS*http://wmts-mapa-lidar.idee.es/lidar*EL.GridCoverageDSM*GoogleMapsCompatible*Modelo%20Digital%20de%20Superficies%20LiDAR*true*image/png*true*true*true</pre>
    >     + <pre>WMTS*https://www.ign.es/wmts/ign-base?*IGNBaseTodo*GoogleMapsCompatible*IGNBaseTodo*false*image/png*true*true*true</pre>
    >     + <pre>WMS*Limite%20administrativo*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeBoundary*true*false**1.1.1*true*true*true</pre>
    >     + <pre>WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true</pre>
    >     + <pre>KML*Delegaciones*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false*false*true</pre>


* Ejemplo 3: [Parametrización Visualizadores](https://www.ign.es/iberpix/visor/?zoom=14&srs=EPSG:4326&center=-7.1,38.68&layers=WMS*Limite*https://www.ign.es/wms-inspire/unidades-administrativas*AU.AdministrativeBoundary*true*false**1.3.0*true*true*true) (Visores externos que usan la API-CNIG para la construcción de sus mapas). 

Podemos acceder, por ejemplo, al visor Iberpix sin especificar parámetros:
[https://www.ign.es/iberpix/visor](https://www.ign.es/iberpix/visor)

Aunque si el usuario necesita especificar unos valores específicos sobre el nivel de zoom, SRS, centro o capas a mostrar en el mapa lo podrá hacer mediante la parametrización en visualizadores.
Ejemplo:

```
https://www.ign.es/iberpix/visor/?zoom=14&srs=EPSG:4326&center=-7.1,38.68&layers=WMS*Limite*https://www.ign.es/wms-inspire/unidades-administrativas*AU.AdministrativeBoundary*true*false**1.3.0*true*true*true
```

En caso de no indicar parámetros se tomará los valores por defecto definidos dentro del mismo visor.

[Más información](https://github.com/IGN-CNIG/API-CNIG/wiki/Parametrizaci%C3%B3n-Visualizadores). 



### **API JavaScript**

A continuación se muestran algunos ejemplos construidos con la API JavaScript:

* Ejemplo 1: [Visualizador básico con opciones y plugins](https://componentes.cnig.es/api-core/backimglayer.jsp)


    > * [Plugins](https://github.com/IGN-CNIG/API-CNIG/wiki/Plugins):
    >      - [BackImgLayer](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/backimglayer/README.md): new M.plugin.BackImgLayer({...});
    >      - [ShareMap](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/sharemap/README.md): M.plugin.ShareMap({...});
    > * [Opciones](https://github.com/IGN-CNIG/API-CNIG/wiki/Opciones): 
    >      - zoom:5
    >      - maxZoom:20
    >      - minZoom:4
    >      - center:[-467062.8225, 4683459.6216]

* Ejemplo 2: [Visualizador con controles, opciones, plugins y capas KML, WMTS y WMS](https://componentes.cnig.es/api-core/visor.jsp)

    > * [Plugins](https://github.com/IGN-CNIG/API-CNIG/wiki/Plugins):
    >      - [IGNsearchLocator](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/ignsearchlocator/README.md): new M.plugin.IGNSearchLocator({...});
    >      - [Attributions](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/attributions/README.md): new M.plugin.attributions({...});
    >      - [ShareMap](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/sharemap/README.md): M.plugin.ShareMap({...});
    >      - [XYLocator](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/xylocator/README.md): M.plugin.XYLocator({...})
    >      - [ZoomExtent](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/zoomextent/README.md): M.plugin.ZoomExtent()
    >      - [MouseSRS](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/mousesrs/README.md): M.plugin.MouseSRS({...})
    >      - [TOC](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/toc/README.md): M.plugin.TOC({...})
    > * [Controles](https://github.com/IGN-CNIG/API-CNIG/wiki/Controles-b%C3%A1sicos): [panzoom](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Panzoom),[scale](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Scale), [scaleline](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Scaleline), [rotate](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Rotate), [location](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Location), [backgroundlayers](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Backgroundlayers) y [getfeatureinfo](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Getfeatureinfo)
    > * [Capas](https://github.com/IGN-CNIG/API-CNIG/wiki/Capas):
    >      - [WMS](https://github.com/IGN-CNIG/API-CNIG/wiki/WMS): new M.layer.WMS({...});
    >      - [WMTS](https://github.com/IGN-CNIG/API-CNIG/wiki/WMTS): new M.layer.WMTS({...});
    >      - [KML](https://github.com/IGN-CNIG/API-CNIG/wiki/KML): new M.layer.KML({...});

* Ejemplo 3: [Visualizador en Geográficas - contiene un control, plugins y capas](https://componentes.cnig.es/api-core/WebSemantica.jsp)
    > * [Plugins](https://github.com/IGN-CNIG/API-CNIG/wiki/Plugins):
    >      - [Attributions](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/attributions/README.md): new M.plugin.Attributions({...});
    >      - [MouseSRS](https://github.com/IGN-CNIG/API-CNIG/blob/master/api-ign-js/src/plugins/mousesrs/README.md): new M.plugin.attributions({...});
    > * [Control](https://github.com/IGN-CNIG/API-CNIG/wiki/Controles-b%C3%A1sicos): [scale](https://github.com/IGN-CNIG/API-CNIG/wiki/M.control.Scale)
    > * [Capas](https://github.com/IGN-CNIG/API-CNIG/wiki/Capas):
    >      - [WMTS](https://github.com/IGN-CNIG/API-CNIG/wiki/WMTS): <pre>WMTS*https://www.ign.es/wmts/ign-base?*IGNBaseTodo*EPSG:4326*Callejero*false</pre>
