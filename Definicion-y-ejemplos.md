El API provee de un servicio REST que, mediante una URL, permite construir un visualizador sin conocimientos previos. El visualizador puede ser incrustada en cualquier web mediante un iframe.

**Ejemplo de como cargar una capa en un iframe**:
```html
<iframe 
  id="CapaRaster" 
  title="CapaRaster" 
  width="800" 
  height="700"
  src="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/mapa-raster?*MTN*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5">
</iframe>
```

**Ejemplo de como cargar controles en un iframe**:
```html
<iframe 
  id="CapaRaster" 
  title="CapaRaster" 
  width="800" 
  height="700"
  src="https://componentes.cnig.es/api-core/?controls=scale,backgroundlayers">
</iframe>
```
Por tanto, mediante parámetros en la URL, podremos configurar un mapa.  
**Parámetros disponibles:** https://github.com/IGN-CNIG/API-CNIG/wiki/Parametrizaci%C3%B3n-API-REST

## Ejemplos:
### Ejemplos de Capas
**Capa WMS**:  
```https://componentes.cnig.es/api-core/?layers=WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5```  

**Capa WMTS**:  
```https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5```  

**Capa GeoJSON**:  
```https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true*```   

### Ejemplos de Opciones
**Zoom**:  
```https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&zoom=5```   

**Center**:  
```https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544*true&zoom=5```   

### Ejemplos de Controles
**Control Location**:  
```https://componentes.cnig.es/api-core/?controls=location```  

**Control Backgroundlayers**:  
```https://componentes.cnig.es/api-core/?controls=backgroundlayers```  
 