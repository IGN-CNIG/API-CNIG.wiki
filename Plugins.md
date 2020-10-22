Los **plugins** son organizaciones funcionales de uno o más controles que ofrecen utilidades específicas que, a diferencia de los [controles básicos](../wiki/Controles-b%C3%A1sicos), suelen usarse sólo en escenarios concretos, por lo que se separan del _core_ o núcleo principal del API para no penalizar con su descarga a quien no los necesite. Algunos ejemplos son el plugin de búsquedas del IGN o el plugin de atribuciones.

Por esa razón, cada plugin tiene sus propios ficheros de recursos, que deben importarse junto a los del core, tal como se indica en la sección de [primeros pasos de esta wiki](../wiki/Primeros-pasos).

Ejemplo de ficheros a añadir para un plugin:
```html
<!-- Estilo -->
<link type="text/css" rel="stylesheet" href="https://componentes.cnig.es/api-core/assets/css/apiign.ol.min.css">
<link href="https://componentes.cnig.es/api-core/plugins/ignsearch/ignsearch.ol.min.css" rel="stylesheet" />

...

<!-- Javascript -->
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/apiign.ol.min.js"></script>
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/configuration.js"></script>

<script type="text/javascript" src="https://componentes.cnig.es/api-core/plugins/ignsearch/ignsearch.ol.min.js"></script>
```


El conjunto de plugins incluidos en el core del API es el siguiente:

Plugin | Descripción
---|---
[attributions](../blob/master/api-ign-js/src/plugins/attributions/README.md) | Habilita la visualización de atribuciones de las capas del mapa
[backimglayer](../blob/master/api-ign-js/src/plugins/backimglayer/README.md) | Plugin que permite la elección de capas de fondo mediante imágenes o thumbnails
[geometrydraw](../blob/master/api-ign-js/src/plugins/geometrydraw/README.md) | Plugin que permite el dibujo y edición de geometrías sobre un mapa, así como su descarga.
[ignsearch](../blob/master/api-ign-js/src/plugins/ignsearch/README.md) | Habilita las búsquedas de direcciones y topónimos sobre los servicios del IGN. Incluye utilidad de geocodificación inversa
[measurebar](../blob/master/api-ign-js/src/plugins/measurebar/README.md) | Herramienta de medición de áreas y distancias.
[mousesrs](../blob/master/api-ign-js/src/plugins/mousesrs/README.md) | Muestra las coordenadas del ratón sobre el mapa y sistema de referencia
[popup](../blob/master/api-ign-js/src/plugins/popup/README.md) | Plugin que muestra información sobre el visor y acceso al manual de uso.
[predefinedzoom](../blob/master/api-ign-js/src/plugins/predefinedzoom/README.md) | Plugin que permite centrar la vista en ún área predefinida
[printermap](../blob/master/api-ign-js/src/plugins/printermap/README.md) | Plugin que permite imprimir el mapa mostrado
[rescale](../blob/master/api-ign-js/src/plugins/rescale/README.md) | Utilidad que permite hacer zoom a partir de valores introducidos por el usuario
[selectiondraw](../blob/entregas/api-ign-js/src/plugins/selectiondraw/README.md) | Plugin que permite dibujar geometrías y obtenerlas al terminar para ser mostradas o para lanzar filtros espaciales
[sharemap](../blob/master/api-ign-js/src/plugins/sharemap/README.md) | Habilita la compartición de la visión actual del mapa
[toc](../blob/master/api-ign-js/src/plugins/toc/README.md) | Tabla de contenidos simple para la activación/desactivación de la visualización de capas  
[viewhistory](../blob/master/api-ign-js/src/plugins/viewhistory/README.md) | Plugin que permite navegar entre las vistas visitadas del mapa (anterior y posterior)
[xylocator](../blob/master/api-ign-js/src/plugins/xylocator/README.md) | Herramienta para localizar unas coordenadas sobre el mapa, dadas en un sisema de referencia determinado
[zoomextent](../blob/master/api-ign-js/src/plugins/zoomextent/README.md) | Plugin que permite realizar zoom con una caja sobre el mapa
[overviewmap](../blob/master/api-ign-js/src/plugins/overviewmap/README.md) | Mapa de localización de la vista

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