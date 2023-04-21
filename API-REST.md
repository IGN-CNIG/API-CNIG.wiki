La API-REST permite incluir un visualizador interactivo en cualquier página web sin necesidad de disponer de conocimientos específicos en programación ni de SIG (Sistemas de Información Geográfico).

## Definicion y ejemplos
Para utilizar la API-REST de API-CNIG, es necesario realizar peticiones HTTP a la URL de la API correspondiente a cada servicio geoespacial que se desee utilizar.Con esto permite construir un visualizador sin conocimientos previos.  

Por ejemplo: https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true*

El visualizador puede ser incrustada en cualquier web mediante un iframe, por ejemplo:
```html
<iframe 
  id="CapaRaster" 
  title="CapaRaster" 
  width="800" 
  height="700"
  src="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/mapa-raster?*MTN*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5">
</iframe>
```
Más información y ejemplos: https://github.com/IGN-CNIG/API-CNIG/wiki/Definicion-y-ejemplos

## Parametrización API REST
Mediante parámetros en la URL, podremos configurar un mapa, los parámetros posibles a configurar son: https://github.com/IGN-CNIG/API-CNIG/wiki/Parametrizaci%C3%B3n-API-REST

## API REST Base de datos
https://github.com/IGN-CNIG/API-CNIG/wiki/API-REST-base-de-datos
