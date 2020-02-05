**Bienvenido a la wiki de API IGN!**

El API-IGN es una herramienta que permite integrar de una forma muy sencilla un visualizador de mapas interactivo en cualquier página web y configurarlo consumiendo servicios WMS, servicios WFS, ficheros KML, etc. Además, provee la capacidad de añadir una gran cantidad de herramientas y controles.

Para adaptarse a las necesidades de los usuarios y ser mucho más flexible, el API-IGN cuenta con dos APIs. De esta manera, es el propio usuario el que selecciona la que más se adapta a las necesidades que necesite cubrir en cada momento:

A través de una API REST muy sencilla y documentada permite incluir un visualizador interactivo en cualquier página web sin necesidad de disponer de conocimientos específicos en programación ni en el ámbito de los SIG. A través de una API JavaScript que permite crear desde visualizadores de mapas básico hasta otros de mayor complejidad. El API-IGN se presenta como una solución gratuita para la incorporación de clientes de mapas interactivos en nuestras páginas web muy facilmente.

La API se encuentra disponible en la URL:
[http://componentes.ign.es/api-core/](http://componentes.ign.es/api-core/)

A continuación mostramos un ejemplo base completo de la explotación del API. Este ejemplo puede verse funcionando en el siguiente [enlace](https://componentes.ign.es/api-core/visor.jsp).

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0">
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="mapea" content="yes">
    <title>Visor base</title>
    <link type="text/css" rel="stylesheet" href="https://componentes.ign.es/api-core/assets/css/apiign-1.0.0.ol.min.css">
    <link href="https://componentes.ign.es/api-core/plugins/ignsearch/ignsearch.ol.min.css" rel="stylesheet" />
    <link href="https://componentes.ign.es/api-core/plugins/attributions/attributions.ol.min.css" rel="stylesheet" />
    <link href="https://componentes.ign.es/api-core/plugins/xylocator/xylocator.ol.min.css" rel="stylesheet" />
    <link href="https://componentes.ign.es/api-core/plugins/sharemap/sharemap.ol.min.css" rel="stylesheet" />
    <link href="https://componentes.ign.es/api-core/plugins/mousesrs/mousesrs.ol.min.css" rel="stylesheet" />
    <link href="https://componentes.ign.es/api-core/plugins/zoomextent/zoomextent.ol.min.css" rel="stylesheet" />
    <link href="https://componentes.ign.es/api-core/plugins/toc/toc.ol.min.css" rel="stylesheet" />
    </link>
    <style type="text/css">
        html,
        body {
            margin: 0;
            padding: 0;
            height: 100%;
            overflow: hidden;
        }
    </style>

</head>

<body>
    <div id="mapjs" class="m-container"></div>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/vendor/browser-polyfill.js"></script>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/js/apiign-1.0.0.ol.min.js"></script>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/js/configuration-1.0.0.js"></script>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/plugins/ignsearch/ignsearch.ol.min.js"></script>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/plugins/attributions/attributions.ol.min.js"></script>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/plugins/xylocator/xylocator.ol.min.js"></script>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/plugins/sharemap/sharemap.ol.min.js"></script>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/plugins/zoomextent/zoomextent.ol.min.js"></script>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/plugins/mousesrs/mousesrs.ol.min.js"></script>
    <script type="text/javascript" src="https://componentes.ign.es/api-core/plugins/toc/toc.ol.min.js"></script>

    <script type="text/javascript">
        const map = M.map({
            container: 'mapjs',
            controls: ['panzoom', 'scale*true', 'scaleline', 'rotate', 'location', 'backgroundlayers', 'getfeatureinfo'],
            zoom: 5,
            maxZoom: 20,
            minZoom: 4,
            center: [-467062.8225, 4683459.6216],
        });

        const layerinicial = new M.layer.WMS({
            url: 'https://www.ign.es/wms-inspire/unidades-administrativas?',
            name: 'AU.AdministrativeBoundary',
            legend: 'Limite administrativo',
            tiled: false,
        }, {});

        const layerUA = new M.layer.WMS({
            url: 'https://www.ign.es/wms-inspire/unidades-administrativas?',
            name: 'AU.AdministrativeUnit',
            legend: 'Unidad administrativa',
            tiled: false
        }, {});

        const ocupacionSuelo = new M.layer.WMTS({
            url: 'https://wmts-mapa-lidar.idee.es/lidar',
            name: 'EL.GridCoverageDSM',
            legend: 'Modelo Digital de Superficies LiDAR',
            matrixSet: 'GoogleMapsCompatible',
            visibility: false,
        }, {});


        const kml = new M.layer.KML('KML*Delegaciones IGN*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false*false*true');

        map.addLayers([ocupacionSuelo, layerinicial, layerUA, kml]);

        const mp = new M.plugin.IGNSearch({
            servicesToSearch: 'gn',
            maxResults: 10,
            isCollapsed: false,
            noProcess: 'municipio,poblacion',
            countryCode: 'es',
            reverse: true,
        });
        const mp2 = new M.plugin.Attributions({
            mode: 1,
            scale: 10000,
        });

        const mp3 = new M.plugin.ShareMap({
            baseUrl: 'https://componentes.ign.es/api-core/',
            position: 'BR',
        });
        const mp4 = new M.plugin.XYLocator({
            position: 'TL',
        });
        const mp6 = new M.plugin.ZoomExtent();
        const mp7 = new M.plugin.MouseSRS({
            srs: 'EPSG:4326',
            label: 'WGS84',
            precision: 6,
            geoDecimalDigits: 4,
            utmDecimalDigits: 2,
        });

        const mp8 = new M.plugin.TOC({
            collapsed: false,
        });

        map.addPlugin(mp);
        map.addPlugin(mp2);
        map.addPlugin(mp3);
        map.addPlugin(mp4);
        map.addPlugin(mp6);
        map.addPlugin(mp7);
        map.addPlugin(mp8);
    </script>
</body>

</html>