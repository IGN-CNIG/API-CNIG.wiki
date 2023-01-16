Permite definir las características de todos los atributos de la simbología, para cada tipo de geometría que queramos que aplique en nuestra capa: 

```javascript
let estilo1 = new M.style.Generic({
   point: {
     // Definición atributos para puntos
   },
   polygon: {
    // Definición atributos para polígonos
   },
   line: {
    // Definición atributos para lineas
   }
});
```
Solo son necesarias las definiciones que apliquen a la capa. Es decir, si la capa contiene únicamente elementos de tipo punto, bastaría con incluir la definición 'point'. Si la capa contiene elementos de tipo punto y poligonal, bastaría con incluir las definiciones 'point' y 'polygon'. El estilo definido para un tipo de geometría que no exista en la capa se ignora. 

A continuación se describen los parámetros de cada tipo de geometría:  
&nbsp;&nbsp;&nbsp;&#8226; [Point](M.style.Generic#point)  
&nbsp;&nbsp;&nbsp;&#8226; Line  
&nbsp;&nbsp;&nbsp;&#8226; Polygon  
