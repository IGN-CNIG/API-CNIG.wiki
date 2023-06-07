Los [**plugins**](https://componentes.cnig.es/api-core/test.html) o componentes son funcionalidades que ofrecen utilidades específicas que, a diferencia de los [controles básicos](../wiki/Controles-b%C3%A1sicos), suelen usarse en escenarios concretos, por lo que se separan del _core_ o núcleo principal de la API para no penalizar con su descarga a quien no los necesite. Algunos ejemplos son el [plugin de búsquedas del IGN](../blob/master/api-ign-js/src/plugins/ignsearchlocator/README.md) o el [plugin de atribuciones](../blob/master/api-ign-js/src/plugins/attributions/README.md).

Por esa razón, cada plugin tiene sus propios ficheros de recursos, que deben importarse junto a los del core, tal como se indica en la sección de [primeros pasos de esta wiki](../wiki/1.3.-Primeros-pasos).

Ejemplo de ficheros a añadir para incluir el plugin [ignsearchlocator](../blob/master/api-ign-js/src/plugins/ignsearchlocator/README.md), que habilita las búsquedas de direcciones y topónimos sobre los servicios del IGN. Estas librerías se añaden a las del _core_ o núcleo principal de la API:

```html
<!-- Estilo -->
<link type="text/css" rel="stylesheet" href="https://componentes.cnig.es/api-core/assets/css/apiign.ol.min.css">

<!-- Estilo para ignsearchlocator-->
<link href="https://componentes.cnig.es/api-core/plugins/ignsearchlocator/ignsearchlocator.ol.min.css" rel="stylesheet" />

...

<!-- Javascript -->
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/apiign.ol.min.js"></script>
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/configuration.js"></script>

<!-- Javascript ignsearchlocator-->
<script type="text/javascript" src="https://componentes.cnig.es/api-core/plugins/ignsearchlocator/ignsearchlocator.ol.min.js"></script>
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
[predefinedzoom](../blob/master/api-ign-js/src/plugins/predefinedzoom/README.md) | Plugin que permite centrar la vista en ún área predefinida.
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
[viewhistory](../blob/master/api-ign-js/src/plugins/viewhistory/README.md) | Plugin que permite navegar entre las vistas visitadas del mapa (anterior y posterior).
[viewmanagement](../blob/master/api-ign-js/src/plugins/viewmanagement/README.md) | Plugin que permite utilizar diferentes herramientas de zoom: centrar el mapa en las vistas indicadas, zoom con una caja, navegar entre las vistas visitadas y acercar o alejar a una vista del mapa. 
[xylocator](../blob/master/api-ign-js/src/plugins/xylocator/README.md) | Herramienta para localizar unas coordenadas sobre el mapa, dadas en un sistema de referencia determinado.
[zoomextent](../blob/master/api-ign-js/src/plugins/zoomextent/README.md) | Plugin que permite realizar zoom con una caja sobre el mapa.
[zoompanel](../blob/master/api-ign-js/src/plugins/zoompanel/README.md) | Plugin que ofrece diferentes herramientas de zoom.

En la carpeta principal de cada uno existe un fichero README.md que lo documenta: _descripción_, _ficheros de recursos_ y _ejemplos_.  

**Estructura interna**

Existen unas normas y pautas establecidas para el desarrollo de plugins, que garantizan homogeneidad en su estructura interna, y facilitan el desarrollo de nuevos componentes.

El mapa gestiona los plugins a través de los siguientes métodos:  
```javascript
// Añadir plugin al mapa
var p = new M.plugin.NombrePlugin();
mapajs.addPlugin(p);

// Obtener plugins del mapa
var arrayPlugins = mapajs.getPlugins();

// Eliminar plugin del mapa
mapajs.removePlugins(p);
```