Los **plugins** son organizaciones funcionales de uno o más controles que ofrecen utilidades específicas que, a diferencia de los [controles básicos](https://github.com/administradorcnig/APICore/wiki/Controles-b%C3%A1sicos), suelen usarse sólo en escenarios concretos, por lo que se separan del _core_ o núcleo principal del API para no penalizar con su descarga a quien no los necesite. Algunos ejemplos son el plugin de búsquedas del IGN o el plugin de atribuciones.

Por esa razón, cada plugin tiene sus propios ficheros de recursos, que deben importarse junto a los del core, tal como se indica en la sección de [primeros pasos de esta wiki](https://github.com/administradorcnig/APICore/wiki/Primeros-pasos).

El conjunto de plugins incluidos en el core del API es el siguiente:

Plugin | Descripción
---|---
[attributions](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/attributions/README.md) | Habilita la visualización de atribuciones de las capas del mapa
[backimglayer](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/backimglayer/README.md) | Plugin que permite la elección de capas de fondo mediante imágenes o thumbnails
[ignsearch](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/ignsearch/README.md) | Habilita las búsquedas de direcciones y topónimos sobre los servicios del IGN. Incluye utilidad de geocodificación inversa
[mousesrs](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/mousesrs/README.md) | Muestra las coordenadas del ratón sobre el mapa y sistema de referencia
[predefinedzoom](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/predefinedzoom/README.md) | Plugin que permite centrar la vista en ún área predefinida
[rescale](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/rescale/README.md) | Utilidad que permite hacer zoom a partir de valores introducidos por el usuario
[selectiondraw](https://github.com/administradorcnig/APICore/blob/entregas/api-ign-js/src/plugins/selectiondraw/README.md) | Plugin que permite dibujar geometrías y obtenerlas al terminar para ser mostradas o para lanzar filtros espaciales
[sharemap](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/sharemap/README.md) | Habilita la compartición de la visión actual del mapa
[toc](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/toc/README.md) | Tabla de contenidos simple para la activación/desactivación de la visualización de capas  
[viewhistory](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/viewhistory/README.md) | Plugin que permite navegar entre las vistas visitadas del mapa (anterior y posterior)
[xylocator](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/xylocator/README.md) | Herramienta para localizar unas coordenadas sobre el mapa, dadas en un sisema de referencia determinado
[zoomextent](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/zoomextent/README.md) | Plugin que permite realizar zoom con una caja sobre el mapa
[geometrydraw](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/geometrydraw/README.md) | Plugin que permite el dibujo y edición de geometrías sobre un mapa, así como su descarga.
[ignhelp](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/ignhelp/README.md) | Plugin que muestra información sobre el visor y acceso al manual de uso.
[measurebar](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/measurebar/README.md) | Herramienta de medición de áreas y distancias.
[overviewmap](https://github.com/administradorcnig/APICore/blob/master/api-ign-js/src/plugins/overviewmap/README.md) | Mapa de localización de la vista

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