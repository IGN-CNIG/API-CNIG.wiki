Los **plugins** son organizaciones funcionales de uno o más controles que ofrecen utilidades específicas que, a diferencia de los [controles básicos](https://github.com/administradorcnig/APICore/wiki/Controles-b%C3%A1sicos), suelen usarse sólo en escenarios concretos, por lo que se separan del _core_ o núcleo principal del API para no penalizar con su descarga a quien no los necesite. Algunos ejemplos son el plugin de búsquedas del IGN o el plugin de atribuciones.

Por esa razón, cada plugin tiene sus propios ficheros de recursos, que deben importarse junto a los del core de Mapea, tal como se indica en la sección de [primeros pasos de esta wiki](https://github.com/administradorcnig/APICore/wiki/Primeros-pasos).

El conjunto de plugins incluidos en el core del API es el siguiente:

Plugin | Descripción
---|---
[attributions](https://github.com/administradorcnig/APICore/blob/develop/api-ign-js/src/plugins/attributions/README.md) | Habilita la visualización de atribuciones de las capas del mapa
[ignsearch](https://github.com/administradorcnig/APICore/blob/develop/api-ign-js/src/plugins/ignsearch/README.md) | Habilita las búsquedas de direcciones y topónimos sobre los servicios del IGN. Incluye utilidad de geocodificación inversa
[mousesrs](https://github.com/administradorcnig/APICore/blob/develop/api-ign-js/src/plugins/mousesrs/README.md) | Muestra las coordenadas del ratón sobre el mapa y sistema de referencia
[sharemap](https://github.com/administradorcnig/APICore/blob/develop/api-ign-js/src/plugins/sharemap/README.md) | Habilita la compartición de la visión actual del mapa
[toc](https://github.com/administradorcnig/APICore/blob/develop/api-ign-js/src/plugins/toc/README.md) | Tabla de contenidos simple para la activación/desactivación de la visualización de capas  
[xylocator](https://github.com/administradorcnig/APICore/blob/develop/api-ign-js/src/plugins/xylocator/README.md) | Herramienta para localizar unas coordenadas sobre el mapa, dadas en un sisema de referencia determinado
[zoomextent](https://github.com/administradorcnig/APICore/blob/develop/api-ign-js/src/plugins/zoomextent/README.md) | Habilita la realización de zoom a la extensión del mapa

En la carpeta principal de cada uno existe un fichero README.md que lo documenta: _descripción_, _ficheros de recursos_ y _ejemplos_.  

Existen plugins adicionales externos al core de Mapea, desarrollados tanto por el propio proyecto SIGCorporativo como por terceros. La distribución y características de estos variará según el desarrollador.

**Estructura interna**

Existen unas normas y pautas establecidas para el desarrollo de plugins, que garantizan homogeneidad en su estructura interna, y facilitan el desarrollo de nuevos componentes. Estas normas y pautas están recogidas con detalle en la  **[guía de desarrollo de plugins](https://github.com/sigcorporativo-ja/Mapea4-dev-webpack/wiki)**.  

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

doc API: [M.Plugin](http://mapea4-sigc.juntadeandalucia.es/doc/M.Plugin_.html)