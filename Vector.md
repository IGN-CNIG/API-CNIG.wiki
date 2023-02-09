Las capas de tipo Vector es la base de todas las capas vectoriales, de esta capa heredan todas las demás capas vectoriales de la API-CNIG.
```JavaScript
const capaVectorial = new M.layer.Vector({ 
      name: 'capaVectorial'
});
```
Para añadir los "features" a la capa, se tienen que crear con [M.Feature](https://github.com/IGN-CNIG/API-CNIG/wiki/features) y incluirlo a la capa utilizando el método ```addFeatures()```. 
```JavaScript
capaVectorial.addFeatures([features])
```
