Las capas de tipo Vector son la base de todas las capas vectoriales, de esta capa heredan todas las capas vectoriales de la API-CNIG.
```JavaScript
const capaVectorial = new M.layer.Vector({ 
      name: 'capaVectorial'
});
```
Para añadir los objetos geográficos (features) a la capa, se tienen que crear con [M.Feature](https://github.com/IGN-CNIG/API-CNIG/wiki/features) e incluirlo a la capa utilizando el método ```addFeatures()```. 
```JavaScript
// creamos feature
const feature = new M.Feature("feature1", {
  "type": "Feature",
  "properties": {},
  "geometry": {
    "type": "Point",
    "coordinates": [
      -5.5810546875,
      36.19995805932895
    ]
  }
});
// lo añadimos a la capa
capaVectorial.addFeatures([feature])
```
 ⚠️  Las capas Vector son unas capas vectoriales básicas, **no tienen el parámetro extract**. El parámetro extract en las capas vectoriales activa la consulta por click en el objeto geográfico.

 ⚠️  Las capas Vector deben de estar previamente cargadas en el mapa antes de añadir los objetos geográficos.

Parámetros options y vendorOptions:
* **options**: Estas opciones se mandarán a la implementación de la capa.
  * style. Define el estilo de la capa.
  * minZoom. Zoom mínimo aplicable a la capa.
  * maxZoom. Zoom máximo aplicable a la capa.
  * visibility. Define si la capa es visible o no. Verdadero por defecto.
  * displayInLayerSwitcher. Indica si la capa se muestra en el selector de capas.
  * opacity. Opacidad de capa, por defecto 1.
* **vendorOptions**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad). Ejemplo vendorOptions:
```javascript
{
 opacity: 0.1,
}
```

### Ejemplo completo de creación de capa Vector:
```javascript
const capaVectorial = new M.layer.Vector({
  name: 'capaVectorial'
}, {
  // aplica un estilo a la capa
  style: new M.style.Point({
    radius: 5,
    fill: {
      color: 'red'
    }
  }),
  minZoom: 10 // zoom mínimo aplicable a la capa
}, {
  opacity: 0.5, // aplica opacidad a la capa
});
```

