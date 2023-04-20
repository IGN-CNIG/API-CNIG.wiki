## ¿Qué es una capa ráster? 
Son de tipo **raster** cuando consisten en imágenes, formadas a su vez por un conjunto de pixeles, creadas generalmente por servidores de mapas externos al cliente en función de los parámetros que indiquemos. El cliente, por tanto, recibe una _representación_ de los datos geográficos, no los datos en sí. 

## Formatos
API CNIG soporta los siguientes tipos de capas raster:
  
[WMS](../wiki/WMS), [WMTS](../wiki/WMTS), [TMS](../wiki/TMS), [XYZ](../wiki/XYZ)

Existen varios métodos que permiten gestionar las capas de un mapa.  

``` javascript
// Acceder y eliminar las capas del mapa
const capas = mapajs.getLayers();
mapajs.removeLayers(layer1); // eliminar una capa 
mapajs.removeLayers([layer1, layer2, layer3]); // o varias capas
```

// Capas específicas por atributo: WMS, WFS, KML, WMTS
const layersWMS = mapajs.getWMS({name:'batimetría'}); // capas WMS que cumplen la condicion

// Buscar las capas base, si hay alguna
const capasBase = mapajs.getBaseLayers(); // capas WMS o WMTS que sean base

## Ejemplos
**Servicio WMS Ráster**:  
https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/WMSraster01.html  
**Servicio WMS capa vectorial**:  
https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/WMSvector01.html  
**Servicio WMTS ráster**:  
https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/WMTSraster01.html    
**Servicio de teselas ráster**:  
https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/TMSraster01.html   
**Servicios ráster TMS y XYZ**:  
https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/TMSraster02.html 