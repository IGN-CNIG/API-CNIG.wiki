Los [**plugins**](https://componentes.cnig.es/api-core/test.html) o componentes son funcionalidades que ofrecen utilidades específicas que, a diferencia de los [controles básicos](../wiki/Controles-b%C3%A1sicos), suelen usarse en escenarios concretos, por lo que se separan del _core_ o núcleo principal de la API para no penalizar con su descarga a quien no los necesite.
Por esa razón, cada plugin tiene sus propios ficheros de recursos, que deben importarse junto a los del core, tal como se indica en la sección de [primeros pasos de esta wiki](../wiki/1.3.-Primeros-pasos).

Ejemplo de ficheros a añadir para incluir el plugin [information](../blob/master/api-ign-js/src/plugins/information/README.md), que permite hacer la petición GetFeatureInfo sobre las capas que lo permitan. Estas librerías se añaden a las del _core_ o núcleo principal de la API:

```html
<!-- Estilo principal de la API-CORE -->
<link type="text/css" rel="stylesheet" href="https://componentes.cnig.es/api-core/assets/css/apiign.ol.min.css">

<!-- Estilo para el plugin information-->
<link href="https://componentes.cnig.es/api-core/plugins/information/information.ol.min.css" rel="stylesheet" />

// Resto de ficheros CSS necesarios

<!-- Javascript API-CORE -->
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/apiign.ol.min.js"></script>
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/configuration.js"></script>

<!-- Javascript plugin information-->
<script type="text/javascript" src="https://componentes.cnig.es/api-core/plugins/information/information.ol.min.js"></script>

// Restos de ficheros JS necesarios

// Creamos mapa
const mapjs = M.map({
  container: 'mapjs', //id del contenedor del mapa
  maxZoom: 20,
  minZoom: 5,
  center: [-467062.8225, 4683459.6216],
});

// Una vez importado los ficheros necesarios podemos crear el plugin y añadirlo al mapa:
const plugin = new M.plugin.Information({});
mapajs.addPlugin(p);

// Podemos obtener todos los plugins añadidos al mapa con el método getPlugins()
mapajs.getPlugins()

// Y podemos eliminar todos/algunos plugins del mapa con el método removePlugins()
mapajs.removePlugins(mapajs.getPlugins());
```


El conjunto de plugins que extiende el core de la API CNIG pueden verse en su [**página de test**](https://componentes.cnig.es/api-core/test.html), donde además es posible observar y cambiar la parametrización.

Para conocer con mas detalle los parámetros y configuración de los plugins puede consultar su documentación a continuación:

Plugin | Descripción
---|---
[attributions](../blob/master/api-ign-js/src/plugins/attributions/README.md) | Habilita la visualización de atribuciones de las capas del mapa.
[backimglayer](../blob/master/api-ign-js/src/plugins/backimglayer/README.md) | Plugin que permite la elección de capas de fondo mediante imágenes o thumbnails.
[buffer](../blob/master/api-ign-js/src/plugins/buffer/docs/README.md) | Plugin que permite el cálculo de áreas de influencia sobre geometrías que se van dibujando sobre la vista.
[comparepanel](../blob/master/api-ign-js/src/plugins/comparepanel/README.md) | Plugin recopila los comparadores.
[contactlink](../blob/master/api-ign-js/src/plugins/contactlink/README.md) | Plugin que sirve como punto de conexión entre visualizadores. Provee de enlaces a sitios web, redes sociales y correos institucionales. Esta extensión contiene los enlaces a "[descargas CNIG](https://centrodedescargas.cnig.es/CentroDescargas/index.jsp)", "[comparador PNOA](https://visualizadores.ign.es/comparador_pnoa/)", "[visualizador 3D](http://www.ign.es/3d-stereo/)" y "[Fototeca](https://fototeca.cnig.es/fototeca/)".
[fulltoc](../blob/master/api-ign-js/src/plugins/fulltoc/README.md) | Plugin que permite gestionar y cargar wms y wmts y configurar opacidad, estilos, visibilidad y consulta de metadatos.
[geometrydraw](../blob/master/api-ign-js/src/plugins/geometrydraw/README.md) | Plugin que permite el dibujo y edición de geometrías sobre un mapa, así como su descarga.
[georefimage](../blob/master/api-ign-js/src/plugins/georefimage/README.md) | Plugin que permite la descarga de la imagen georeferenciada que se muestra en pantalla.
[ignsearchlocator](../blob/master/api-ign-js/src/plugins/ignsearchlocator/README.md) | Plugin que permite la búsqueda de Direcciones postales y Topónimos.
[infocatastro](../blob/master/api-ign-js/src/plugins/infocatastro/README.md) | Plugin que muestra la referencia catastral para un punto y provee de enlace a la información de la DGC.
[incicarto](../blob/master/api-ign-js/src/plugins/incicarto/README.md) | Plugin que permite la identificación de incidencias sobre la cartografía.
[infocoordinates](../blob/master/api-ign-js/src/plugins/infocoordinates/README.md) | Plugin que muestra las coordenadas de los puntos que se van señalando en el mapa.
[information](../blob/master/api-ign-js/src/plugins/information/README.md) | Plugin que muestra información GetFeatureInfo mediante activación de plugin.
[lyrcompare](../blob/master/api-ign-js/src/plugins/lyrcompare/README.md) | Plugin que permite comparar varias capas sobre una cartografía base.
[measurebar](../blob/master/api-ign-js/src/plugins/measurebar/README.md) | Herramienta de medición de áreas y distancias.
[mirrorpanel](https://github.com/IGN-CNIG/API-CNIG/tree/master/api-ign-js/src/plugins/mirrorpanel#readme) | Plugin que permite comparar varias capas dividiendo la pantalla en varias partes.
[mousesrs](../blob/master/api-ign-js/src/plugins/mousesrs/README.md) | Muestra las coordenadas del ratón sobre el mapa y sistema de referencia.
[overviewmap](../blob/master/api-ign-js/src/plugins/overviewmap/README.md) | Mapa de localización sobre la vista.
[popup](../blob/master/api-ign-js/src/plugins/popup/README.md) | Plugin que muestra información sobre el visor y acceso al manual de uso.
[printermap](../blob/master/api-ign-js/src/plugins/printermap/README.md) | Plugin que permite imprimir el mapa mostrado.
[queryattributes](../blob/master/api-ign-js/src/plugins/queryattributes/README.md) | Plugin aplicar filtros sobre las capas de un mapa y visualizar de forma gráfica las features que cumplen los filtros. Permite guardar consultas, combinarlas y exportar los resultados de estas.
[rescale](../blob/master/api-ign-js/src/plugins/rescale/README.md) | Utilidad que permite hacer zoom a partir de valores introducidos por el usuario.
[selectiondraw](../blob/master/api-ign-js/src/plugins/selectiondraw/README.md) | Plugin que permite dibujar geometrías y obtenerlas al terminar para ser mostradas o para lanzar filtros espaciales.
[selectionzoom](../blob/master/api-ign-js/src/plugins/selectionzoom/README.md) | Plugin que permite la elección de cada de fondo mediante previsualización de las posibles capas.
[sharemap](../blob/master/api-ign-js/src/plugins/sharemap/README.md) | Habilita la compartición de la visión actual del mapa.
[stylemanager](../blob/master/api-ign-js/src/plugins/stylemanager/README.md) | Permite la edición de estilos en las capas vectoriales.
[timeline](../blob/master/api-ign-js/src/plugins/timeline/README.md) | Plugin de línea del tiempo.
[toc](../blob/master/api-ign-js/src/plugins/toc/README.md) | Tabla de contenidos simple para la activación/desactivación de la visualización de capas.
[topographicprofile](../blob/master/api-ign-js/src/plugins/topographicprofile/README.md) | Muestra la topografía de una zona marcada por el usuario.
[transparency](../blob/master/api-ign-js/src/plugins/transparency/README.md) | Plugin que permite aplicar un efecto de transparencia a la capa seleccionada.
[vectors](../blob/master/api-ign-js/src/plugins/vectors/README.md) | Plugin que permite el dibujo y edición de geometrías sobre un mapa, así como su descarga.
[viewmanagement](../blob/master/api-ign-js/src/plugins/viewmanagement/README.md) | Plugin que permite utilizar diferentes herramientas de zoom: centrar el mapa en las vistas indicadas, zoom con una caja, navegar entre las vistas visitadas y acercar o alejar a una vista del mapa. 
[xylocator](../blob/master/api-ign-js/src/plugins/xylocator/README.md) | Herramienta para localizar unas coordenadas sobre el mapa, dadas en un sistema de referencia determinado.

En la carpeta principal de cada uno existe un fichero README.md que lo documenta: _descripción_, _ficheros de recursos_ y _ejemplos_.  


### Plugins obsoletos
Plugin | Descripción
---|---
[beautytoc](../blob/master/api-ign-js/src/plugins/beautytoc/README.md) | Muestra una tabla de contenidos con las capas disponibles para mostrar.
[calendar](../blob/master/api-ign-js/src/plugins/calendar/README.md) | Muestra información sobre la página y manual de uso.
[georefimage2](../blob/master/api-ign-js/src/plugins/georefimage2/README.md) | Permite la descarga de la imagen georeferenciada que se muestra en pantalla.
[iberpixcompare](../blob/master/api-ign-js/src/plugins/iberpixcompare/README.md) | Plugin compilatorio de comparadores.
[ignsearch](../blob/master/api-ign-js/src/plugins/ignsearch/README.md) | Permite la búsqueda de Direcciones postales (Geocoder de Cartociudad) y Topónimos (Nomenclátor del IGN).
[predefinedzoom](../blob/master/api-ign-js/src/plugins/predefinedzoom/README.md) | Centra el mapa en la/s vista/s indicada/s por parámetro.
[viewhistory](../blob/master/api-ign-js/src/plugins/viewhistory/README.md) | Permite navegar entre las vistas visitadas del mapa (hacia adelante y atrás).
[viewshed](../blob/master/api-ign-js/src/plugins/viewshed/README.md) | Muestra referencia catastral para un punto y provee de enlace a la información de la DGC.
[zoomextent](../blob/master/api-ign-js/src/plugins/zoomextent/README.md) | Permite realizar zoom con una caja sobre el mapa.
[zoompanel](../blob/master/api-ign-js/src/plugins/zoompanel/README.md) | Ofrece diferentes herramientas de zoom.