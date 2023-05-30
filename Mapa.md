La personalización del mapa que queremos construir recae en las siguientes categorías:  
* [**Capas**](https://github.com/IGN-CNIG/API-CNIG/wiki/Capas): Son los datos a mostrar y conforman el mapa que se representará. Actualmente, la API-CNIG acepta los principales orígenes de datos OGC.  
* [**Controles básicos**](https://github.com/IGN-CNIG/API-CNIG/wiki/2.2.-Controles-b%C3%A1sicos-y-opciones) **y** [**plugins**](https://github.com/IGN-CNIG/API-CNIG/wiki/Plugins): Son las herramientas que incluye el mapa y que permiten trabajar con él, tales como herramientas de medición, de coordenadas, etc.  
* [**Paneles**](https://github.com/IGN-CNIG/API-CNIG/wiki/Paneles): La API proporciona una serie de paneles que facilitan la organización de plugins y controles sobre el mapa. 
* [**Opciones**](https://github.com/IGN-CNIG/API-CNIG/wiki/2.2.-Controles-b%C3%A1sicos-y-opciones): Permiten establecer características concretas del mapa o del área a visualizar, como son el centrado en un punto, nivel de zool inicial, sistema de referencia, etc.
* [**Eventos**](https://github.com/IGN-CNIG/API-CNIG/wiki/Eventos): Son disparadores que permiten al programador conocer cuándo ha ocurrido un suceso determinado, de manera que pueda actuar en consecuencia.
* [**Internacionalización**](https://github.com/IGN-CNIG/API-CNIG/wiki/Internacionalizaci%C3%B3n): Permiten establecer un idioma concreto al mapa, controles y plugins. 
* [**Acceso a librerías base**](https://github.com/IGN-CNIG/API-CNIG/wiki/Acceso-librer%C3%ADa-base): Permiten al programador acceder a los objetos de la librería de mapas base sobre la que se coloca la API, y manipularlos directamente.
* **Configuration**: la API-CNIG proporciona unas configuraciones por defecto definidas en el fichero [configuration.js](https://componentes.cnig.es/api-core/js/configuration.js).

Cualquier modificación que se quiera hacer de las configuraciones establecidas por defecto, se debe hacer antes de crear el mapa "M.map". Se utiliza el método `M.config([Parámetro], [NuevoValor])` Ejemplo:  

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
Las configuraciones posibles se pueden ver en dicho [archivo](https://componentes.cnig.es/api-core/js/configuration.js), se pueden destacar las siguientes:
* **DEFAULT_PROJ**: Proyección por defecto,  EPSG:3857*m.
* **GEOPRINT_URL**: Determina la URL del "geoprint", 'https://componentes.cnig.es/geoprint'
* **tms**: Determina la capa base en formato TMS, `TMS*IGNBaseTodo*https://tms-ign-base.idee.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg*true*false*17`



