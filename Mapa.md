### Parámetros de personalización de mapa
La personalización del mapa que queremos construir recae en las siguientes categorías: Capas, controles, opciones, internacionalización y configuration.

Más información: https://github.com/IGN-CNIG/API-CNIG/wiki/Personalizar-el-mapa

### Parámetros de invocación

### Traducción  
Permiten establecer un idioma concreto al mapa, controles y plugins. [Más información](https://github.com/IGN-CNIG/API-CNIG/wiki/i18n).

### Controles
https://github.com/IGN-CNIG/API-CNIG/wiki/Controles-b%C3%A1sicos

### Opciones
Permiten establecer características concretas del mapa o del área a visualizar, como son el centrado en un punto, nivel de zool inicial, sistema de referencia, etc. [Consulta las Opciones existentes](../wiki/Opciones).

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