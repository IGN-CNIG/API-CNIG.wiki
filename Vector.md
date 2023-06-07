Las capas de tipo Vector son la base de todas las capas vectoriales, de esta capa heredan todas las capas vectoriales de la API-CNIG.
```JavaScript
const capaVectorial = new M.layer.Vector({ 
      name: 'capaVectorial'
});
```
Para añadir los objetos geográficos (features) a la capa, se tienen que crear con [M.Feature](https://github.com/IGN-CNIG/API-CNIG/wiki/features) e incluirlo a la capa utilizando el método ```addFeatures()```. 
```JavaScript
capaVectorial.addFeatures([features])
```
 ⚠️  Las capas Vector son unas capas vectoriales básicas, **no tienen el parámetro extract**. El parámetro extract en las capas vectoriales activa la consulta por click en el objeto geográfico.

Parámetros options y vendorOptions:
* **options**: Estas opciones se mandarán a la implementación de la capa.
  * style. Define el estilo de la capa.
  * minZoom. Zoom mínimo aplicable a la capa.
  * maxZoom. Zoom máximo aplicable a la capa.
  * visibility. Define si la capa es visible o no. Verdadero por defecto.
  * displayInLayerSwitcher. Indica si la capa se muestra en el selector de capas.
  * opacity. Opacidad de capa, por defecto 1.
* **vendorOptions**: Opciones para la biblioteca base. Ejemplo vendorOptions:
```javascript
import OLSourceVector from 'ol/source/Vector';
{
 opacity: 0.1,
 source: new OLSourceVector({
   attributions: 'vector',
   ...
 })
}
```
