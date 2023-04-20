La API-REST de API-CNIG es una interfaz de programación de aplicaciones que proporciona acceso a los servicios de datos geográficos del Centro Nacional de Información Geográfica (CNIG) de España. La API está basada en el estilo arquitectónico REST y se utiliza para solicitar información geoespacial de diferentes tipos, como mapas, ...

## Uso
Para utilizar la API-REST de API-CNIG, es necesario realizar peticiones HTTP a la URL de la API correspondiente a cada servicio geoespacial que se desee utilizar.

El API provee de un servicio REST que, mediante una URL, permite construir un visualizador sin conocimientos previos.  
Por ejemplo: https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true*

El visualizador puede ser incrustada en cualquier web mediante un iframe.

### Ejemplos de uso
