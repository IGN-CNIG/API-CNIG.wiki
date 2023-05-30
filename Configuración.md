La API-CNIG proporciona unas configuraciones por defecto definidas en el fichero [configuration.js](https://componentes.cnig.es/api-core/js/configuration.js).

Cualquier modificación que se quiera hacer de las configuraciones establecidas por defecto, se debe hacer antes de crear el mapa "M.map". Ejemplo:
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