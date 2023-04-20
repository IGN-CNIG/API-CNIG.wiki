### Parámetros de personalización de mapa
La personalización del mapa que queremos construir recae en las siguientes categorías: Capas, controles, opciones, internacionalización y configuration.

Más información: https://github.com/IGN-CNIG/API-CNIG/wiki/Personalizar-el-mapa

### Parámetros de invocación
Permiten establecer un idioma concreto al mapa, controles y plugins. [Más información](https://github.com/IGN-CNIG/API-CNIG/wiki/i18n).
  * M.language.getTranslation([nombre_idioma]): Retorna un JSON con todas las traducciones.
  * M.plugin.[nombre_plugin].getJSONTranslations([nombre_idioma]): Retorna un JSON con las traducciones de un plugin.
  * M.language.addTranslation([nombre_idioma]): Permite establecer un idioma concretro al mapa, se tiene que declarar antes que M.map. 
  * M.language.getLang(): Devuelve el idioma actual.
  * M.language.setLang(): Modifica el idioma.

```javascript
M.language.addTranslation('ca', {
    "scale": {
        "title": "Escala",
        "scale": "Escala",
        "level": "Nivel"
    },
    "attributions": {
        "exception": {
            "impl": "La implementació no pot crear controls de Attribution.",
            "mode": "L'opció 'mode' no s'ha establert correctament. Consell: {mode: 1 | 2 | 3}.",
            "type": "L'opció 'type' no ha estat establerta. Quan l'opció 'url' és usada el plugin necessita l'opció 'type'. Valors = geojson | kml | topojson.",
            "layer_name": "L'opció 'layerName' no s'ha establert. Quan l'opció 'url' s'utilitza el connector necessita l'opció 'layerName'."
        },
        "attribution": "atribució",
        "tooltip": "Reconeixements"
    }
});

M.language.setLang('ca');

const mapa = new M.map({
    container: 'map',
    bbox: [-1715858.410945638, 4318997.846225591, 632287.0979749766, 4797187.895177655],
    controls: ['scale*true'],
});
```

### Traducción 
https://github.com/IGN-CNIG/API-CNIG/wiki/i18n

### Controles
https://github.com/IGN-CNIG/API-CNIG/wiki/Controles-b%C3%A1sicos

### Opciones
xxx

### Configuration.js
Por defecto la API-CNIG proporciona unas configuraciones por defecto: [configuration.js](https://componentes.cnig.es/api-core/js/configuration.js)

Para modificar esta configuración se tiene que hacer antes de crear el mapa "M.map". Por ejemplo:
```JavaScript
M.config('tms', {
  base: 'TMS*PNOA-MA*https://tms-pnoa-ma.idee.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg*true*false*19',
});

const map = M.map({
  container: 'mapjs',
  controls: ['scale'],
  zoom: 6,
  bbox: [-3132050.401125163, 3036505.360983581, 983484.0466877755, 5563700.732843714],
});
``` 

### Conexión entre visualizadores
xxx

### Parámetros GET
xxx