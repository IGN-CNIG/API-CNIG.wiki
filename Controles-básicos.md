La API dispone de una serie de **controles básicos**, que se especifican mediante el parámetro '_controls_' en el constructor del mapa, o llamando al método _.addControls_ del mismo. En ambos casos pueden especificarse como cadenas o como objetos:  

```javascript
// Crear controles en el constructor del mapa como cadenas
mapajs = new M.map({
     container:"map",
     controls:['scale','location','backgroundlayers']
});
``` 
```javascript
// Añadir controles
mapajs.addControls(['scale','location','backgroundlayers']);

mapajs.addControls([
    new M.control.Rotate(),
    new M.control.Panzoombar()]);

// Obtener array de controles del mapa
const controles = mapajs.getControls();
// Filtrar controles por nombre
const controlLocation = mapajs.getControls({name:'location'})[0];
``` 
Estos son los controles básicos que incluye el API:
[http://componentes.cnig.es/api-core/api/actions/controls](http://componentes.cnig.es/api-core/api/actions/controls)

- **[panzoombar](../wiki/M.control.Panzoombar)**: Añade una barra de desplazamiento para acercarse/alejarse del mapa.
- **[panzoom](../wiki/M.control.Panzoom)**: Añade botones de '+' y '-' para acercarse y alejarse del mapa.
- **[scale](../wiki/M.control.Scale)**: añade escala numérica.
- **[scaleline](../wiki/M.control.Scaleline)**: añade escala gráfica.     
- **[location](../wiki/M.control.Location)**: Añade un botón de centrado en la posición del usuario. Se le puede indicar si se desea posicionamiento continuo (_tracking_, por defecto a _verdadero_) y alta precisión (_highAccuracy_, por defecto a _falso_).
- **[rotate](../wiki/M.control.Rotate)**: Añade la funcionalidad girar el mapa para que el Norte esté arriba.
- **[backgroundlayers](../wiki/M.control.Backgroundlayers)**: Añade selector de capas base.
- **[getfeatureinfo](../wiki/M.control.Getfeatureinfo)**: Añade la herramienta de consulta de información sobre capas WMS y WMTS a través de su servicio getFeatureInfo. Por defecto, espera _HTML_ como formato de respuesta. Otros formatos soportados son '_gml_' y '_plain_'. Admite también un área de influencia en píxeles de modo opcional:

```javascript
mapajs.addControls(new M.control.GetFeatureInfo(
 'gml', 
 {buffer: 1000}));
``` 
Los controles también pueden activarse o desactivarse por código:
```javascript
const ctrlLocation = mapajs.getControls({name:'location'})[0];
ctrlLocation.activate(); //para activarlo
ctrlLocation.deactivate(); //para desactivarlo
``` 