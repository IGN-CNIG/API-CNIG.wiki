Para añadir un mapa básico a tu página web, realiza los siguientes pasos:

1.- Importa los siguientes ficheros en tu html:
```html
<!-- fichero estilos -->
<link href="https://componentes.ign.es/api-core/assets/css/apiign-x.y.z.ol.min.css" rel="stylesheet" />

<!-- ficheros javascript -->
<script type="text/javascript" src="https://componentes.ign.es/api-core/js/apiign-x.y.z.ol.min.js"></script>
<script type="text/javascript" src="https://componentes.ign.es/api-core/js/configuration-x.y.z.js"></script>
```
Donde _x.y.z_ es el número de la versión a integrar. La versión más reciente es la **1.0.0**  
  
2.- Añade un elemento _div_ donde quieras que se muestre el mapa, asignándole un _id_:
```html
<div id="map"></div>
```

3.- Crea el mapa mediante la siguiente instrucción javascript, especificando el _id_ del _div_ que hemos creado:  
```javascript 

<script type="text/javascript">
mapajs = M.map({
   container:"map"
});
</script>
```
Como no hemos especificado qué datos o capas queremos ver, por defecto API-IGN muestra el **ign-base**, consulta otras secciones de esta wiki para ver cómo cambiarlo y mostrar la información geográfica que quieras. 

**JSONP**

Además de programarlo directamente, otra alternativa al paso 3 sería llamar al API Rest, que generará el código javascript del visor por nosotros. Para este ejemplo básico, únicamente necesitaría conocer el _id_ del _div_ donde dibujar el mapa:
```html  
<script type="text/javascript" src="https://componentes.ign.es/api-core/api/js?container=map"></script>
```
Y en caso de que queramos manipular el objeto mapa después de que nos sea devuelto, podemos indicar como parámetro opcional una función de **callback**:  
```javascript  
<script src="https://componentes.ign.es/api-core/api/js?container=map&callback=mifuncion">
</script>
function mifuncion(json) {
  var mapajs = json;
  mapajs.addControls(['scale', 'location']);
}
```
