**Opciones de personalización**

El API implementa por defecto una serie de propiedades que permiten personalizar el mapa a visualizar. Estas opciones son:

Parámetro | Descripción 
--- | --- |
**zoom** | Nivel de zoom del mapa. 
**maxZoom** |  Zoom máximo aplicable.  
**minZoom** |  Zoom mínimo aplicable.  
**bbox** | Encuadre de visualización del mapa. 
**maxExtent** | Máxima extensión permitida; a diferencia del _bbox_, no se dibujará el mapa fuera de los límites establecidos.
**projection** | Proyección de visualización del mapa.
**center** | Punto central del mapa. 
**label** | Popup con el texto indicado en una coordenada especificada o, en su defecto, en el centro (_center_) establecido del mapa.
**resolutions** | Array con las resoluciones asociadas a cada nivel de zoom del mapa.  

Cada uno de estos parámetros **puede especificarse directamente en el constructor o bien a través de su método _setter_ correspondiente**, al igual que puede obtenerse su valor actual con su método _getter_

### En la construcción del objeto Mapa
```javascript
const mapajs = M.map({
  container: "map",
  controls: ["scale", "location"],
  center: {
    x: 311000,
    y: 4040000,
    draw: true
  },
  projection: "EPSG:25830*m",
  zoom: 9
});
```

### zoom
```javascript
mapajs.setZoom(9);
```
```javascript
const zoom = mapajs.getZoom();
```
### bbox
```javascript
mapajs.setBbox([323020,4126873,374759,4152013]);
```
```javascript
const bbox = mapajs.getBbox();
```
### maxExtent
```javascript
mapajs.setMaxExtent ([323020,4126873,374759,4152013]);
```
```javascript
const maxExtent = mapajs.getMaxExtent();
```
### projection  
```javascript
mapajs.setProjection ("EPSG:4326*d");
```
```javascript
const projection = mapajs.getProjection();
```  
Hay que tener en cuenta que si se cambia el sistema de referencia del mapa, las coordenadas que usemos a partir de ese momento deben ser las del nuevo sistema.  
### center
```javascript
mapajs.setCenter({x:211000,
		          y:4040000,
                  draw: true});

```  
> :bulb: <a> El parámetro _draw_ indica si queremos añadir una chincheta en el punto central establecido</a>

```javascript
const center mapajs.getCenter();

```
### label
```javascript
mapajs.addLabel("texto <b>con html</b>",[211000, 4040000]);

//sin especificar coordenada, se añade en el centro establecido
mapajs.addLabel("texto <b>con html</b>"); 

//para eliminarla
mapajs.removeLabel();
```
```javascript
const label = mapajs.getLabel();
```
### resolutions  
Las resoluciones del mapa establecen las escalas a las que se visualizan las capas en cada nivel de zoom. Si fijamos manualmente las resoluciones, hay que tener en cuenta dos factores:  
* Estaremos indirectamente estableciendo el número de niveles de zoom.
* Si usamos capas cacheadas compatibles con resoluciones específicas, pueden no mostrarse si no casan con las que establezcamos  

El siguiente ejemplo establece resoluciones explícitas para el mapa:
```javascript
// Dos resoluciones = dos niveles de zoom
mapajs.setResolutions([490.4640841686878, 296.4735539465016]);  

// Podemos consultar las resoluciones del mapa
console.log(mapajs.getResolutions());

// También podemos definir las resoluciones en el constructor
const mapajs = M.map({
     container: 'map',
     resolutions: [490.4640841686878, 296.4735539465016, 179.21101876124024],
     projection : 'EPSG:25830*m'
});
```  