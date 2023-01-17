Un ejemplo de parametrización sería:

* **https://www.ign.es/iberpix/visor/?zoom=14&srs=EPSG:4326&center=-7.1,38.68&layers=WMS*PNOA 2010*https://www.ign.es/wms/pnoa-historico*PNOA2010**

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
>
>_'layers=capas'_ capas para mostrar en el visualizador en formato API-REST

El mismo ejemplo para el visualizador de fototeca sería:
* **http://fototeca.cnig.es/fototeca/?zoom=14&srs=EPSG:4326&center=-7.1,38.68&layers=<capas>**

Con esta parametrización cualquier visor podrá usar el plugin **sharemap** para compartir una url apuntando a sí mismo arrastrando estos parámetros. De igual forma que pasaría con el plugin **contactlink** con los visores Fototeca y Comparador PNOA.