La API-CNIG proporciona unas configuraciones por defecto definidas en el fichero [configuration.js](https://componentes.cnig.es/api-core/js/configuration.js).


Cualquier modificación que se quiera hacer de las configuraciones establecidas por defecto, se debe hacer antes de crear el mapa "M.map". Se utiliza el método `M.config([Parámetro], [NuevoValor])` Ejemplos:  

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
```JavaScript
   M.config('backgroundlayers', [
    {
        "id": "mapa",
        "title": "Callejero",
        "layers": [
            "TMS*IGNBaseTodo*https://tms-ign-base.idee.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg*true*false*17"
        ]
    },
    {
        "id": "imagen",
        "title": "Imagen",
        "layers": [
            "TMS*PNOA-MA*https://tms-pnoa-ma.idee.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg*true*false*19"
        ]
    },
    {
        "id": "hibrido",
        "title": "H&iacute;brido",
        "layers": [
            "TMS*PNOA-MA*https://tms-pnoa-ma.idee.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg*true*false*19",
            "TMS*IGNBaseOrto*https://tms-ign-base.idee.es/1.0.0/IGNBaseOrto/{z}/{x}/{-y}.png*true*false*17"
        ]
    }
])
```
Para ver los parámetros desde consola, se puede hacer `M.config.` y te listará todos los parámetros posibles.

Las configuraciones posibles se pueden ver en dicho [archivo](https://componentes.cnig.es/api-core/js/configuration.js), se pueden destacar las siguientes:
* **backgroundlayers**: Capas del control backgroundlayers.
* **DEFAULT_PROJ**: Proyección por defecto,  EPSG:3857*m.
* **GEOPRINT_URL**: Determina la URL del "geoprint", 'https://componentes.cnig.es/geoprint'
* **tms**: Determina la capa base en formato TMS, `TMS*IGNBaseTodo*https://tms-ign-base.idee.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg*true*false*17`