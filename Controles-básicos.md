El API dispone de una serie de **controles básicos**, que se especifican mediante el parámetro '_controls_' en el constructor del mapa, o llamando al método _.addControls_ del mismo. En ambos casos pueden especificarse como cadenas o como objetos:  

```javascript
mapajs = M.map({
     container:"map",
     controls:['scale','location','backgroundlayers','mouse']
});
``` 
```javascript
// Añadir controles
mapajs.addControls(['scale','location','backgroundlayers']);

mapajs.addControls([
    new M.control.rotate(),
    new M.control.panzoombar()]);

// Obtener array de controles del mapa
const controles = mapajs.getControls();
// Filtrar controles por nombre
const controlTOC = mapajs.getControls({name:'layerswitcher'})[0];
``` 
Estos son los controles básicos que incluye el API:

- **[panzoombar](https://github.com/administradorcnig/APICore/wiki/M.control.panzoombar)**: Añade una barra de desplazamiento para acercarse/alejarse del mapa.
- **[panzoom](https://github.com/administradorcnig/APICore/wiki/M.control.panzoom)**: Añade la funcionalidad de desplazamiento con el ratón
- **[scale](https://github.com/administradorcnig/APICore/wiki/M.control.scale)**: añade escala numérica
- **[scaleline](https://github.com/administradorcnig/APICore/wiki/M.control.scaleline)**: añade escala gráfica     
- **[location](https://github.com/administradorcnig/APICore/wiki/M.control.location)**: Añade un botón de centrado en la posición del usuario. Se le puede indicar si se desea posicionamiento continuo (_tracking_, por defecto a _true_) y alta precisión (_highAccuracy_, por defecto a false)
- **[rotate](https://github.com/administradorcnig/APICore/wiki/M.control.rotate)**: Añade la funcionalidad de rotar el mapa
- **[backgroundlayers](https://github.com/administradorcnig/APICore/wiki/M.control.backgroundlayers)**: Añade selector de capas base
- **[getfeatureinfo](https://github.com/administradorcnig/APICore/wiki/M.control.getfeatureinfo)**: Añade la herramienta de consulta de información sobre capas WMS y WMST a través de su servicio getFeatureInfo. Por defecto, espera Html como formato de respuesta. Otros formatos soportados son '_gml_' y '_plain_'. Admite también un buffer en pixeles opcional:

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