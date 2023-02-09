Un ejemplo de parametrización sería:

* **https://www.ign.es/iberpix/visor/?zoom=14&srs=EPSG:4326&center=-7.1,38.68&layers=lista_capas**

Donde:
'https://www.ign.es/iberpix/visor/' es la URL del visualizador Iberpix.

>_'?'_ separa la URL de los parámetros.
>
>_'zoom=14'_ Indica el nivel de zoom 14.
>
>_'&'_ concatena parámetros.
>
>_'srs=EPSG:4326'_ Indica el sistema de referencia según el código EPSG.
>
>_'center=-7.1,38.68'_ indica las coordenadas donde se centra el visualizador en notación decimal para sistemas de coordenadas geográficos y en metros para proyectados.

El mismo ejemplo para el visualizador de fototeca sería:
* **http://fototeca.cnig.es/fototeca/?zoom=14&srs=EPSG:4326&center=-7.1,38.68**

Con esta parametrización cualquier visor podrá usar el plugin **sharemap** para compartir una url apuntando a sí mismo arrastrando estos parámetros. De igual forma que pasaría con el plugin **contactlink** con los visores Fototeca y Comparador PNOA.


Para facilitar al usuario la creación de visualizadores, se ha creado una configuración en el core de la API-CNIG para recoger los valores de los parámetros center, zoom, srs y layers que se le manda al visor por URL:
* M.config.MAP_VIEWER_CENTER
* M.config.MAP_VIEWER_ZOOM
* M.config.MAP_VIEWER_SRS
* M.config.MAP_VIEWER_LAYERS