El API provee de un servicio rest que, mediante una url, permite construir un visualizador sin conocimientos previos. El visualizador puede ser incrustada en cualquier web mediante un iframe.

```html
<iframe 
  id="CapaRaster" 
  title="CapaRaster" 
  width="800" 
  height="700"
  src="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/mapa-raster?*MTN*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5">
</iframe>
```

También se puede cargar controles:
```html
<iframe 
  id="CapaRaster" 
  title="CapaRaster" 
  width="800" 
  height="700"
  src="https://componentes.cnig.es/api-core/?controls=scale,backgroundlayers">
</iframe>
```

**Parámetros disponibles:**
https://github.com/IGN-CNIG/API-CNIG/wiki/Parametrizaci%C3%B3n-API-REST
