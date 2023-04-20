Para añadir un mapa básico a tu página web, realiza los siguientes pasos:

1.- Importa las dependencias en el documento html  (ficheros de estilos y javascript):
```html
<!-- fichero estilos -->
<link href="https://componentes.cnig.es/api-core/assets/css/apiign.ol.min.css" rel="stylesheet" />

<!-- ficheros javascript -->
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/apiign.ol.min.js"></script>
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/configuration.js"></script>
```

2.- Aplica un estilo básico para mostrar el mapa. En este caso se desea que el mapa ocupe el 100% de la página:
```html
<!-- estilo básico -->
<style>
    html,
    body {
        margin: 0;
        padding: 0;
        height: 100%;
    }
</style>
```
  

3.- Añade un elemento _div_ donde quieras que se muestre el mapa, asignándole un _id_:
```html
<div id="map"></div>
```

4.- Crea el mapa mediante la siguiente instrucción javascript, especificando el _id_ del _div_ que hemos creado:  
```javascript 

<script type="text/javascript">
    mapajs = M.map({
        container: "map"
    });
</script>
```
Como no hemos especificado qué datos o capas queremos ver, por defecto API-IGN muestra el **[TMS del ign-base](https://tms-ign-base.idee.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg)**. Más información de cómo personalizar el mapa. 

Ejemplo básico completo mediante JS:
```html
<!DOCTYPE html>
<html>
<head>
    <!-- fichero estilos -->
    <link href="https://componentes.cnig.es/api-core/assets/css/apiign.ol.min.css" rel="stylesheet" />
    <!-- ficheros javascript -->
    <script type="text/javascript" src="https://componentes.cnig.es/api-core/js/apiign.ol.min.js"></script>
    <script type="text/javascript" src="https://componentes.cnig.es/api-core/js/configuration.js"></script>
    <!-- estilo básico -->
    <style>
        html,
        body {
            margin: 0;
            padding: 0;
            height: 100%;
        }
    </style>
</head>
<body>
    <div id="map"></div>
    <script type="text/javascript">
        mapajs = M.map({
            container: "map"
        });
    </script>
</body>
</html>
```

**JSONP**

Una alternativa al paso 4 sería llamar al API Rest, que generará el código javascript del visualizador por nosotros. Para este ejemplo básico, únicamente se necesitaría conocer el _id_ del _div_ donde contener el mapa:
```html  
<script type="text/javascript" src="https://componentes.cnig.es/api-core/api/js?container=map"></script>
```
Y en caso de que queramos manipular el objeto mapa después de que nos sea devuelto, podemos indicar como parámetro opcional una función de **[callback](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function)**:  
```javascript  
<script type="text/javascript">
    function mifuncion(json) {
        var mapajs = json;
        mapajs.addControls(['scale', 'location']);
    }
</script>
<script src="https://componentes.cnig.es/api-core/api/js?container=map&callback=mifuncion">
</script>
```

Ejemplo completo mediante API Rest:
```html
<!DOCTYPE html>
<html>
<head>
    <!-- fichero estilos -->
    <link href="https://componentes.cnig.es/api-core/assets/css/apiign.ol.min.css" rel="stylesheet" />
    <!-- ficheros javascript -->
    <script type="text/javascript" src="https://componentes.cnig.es/api-core/js/apiign.ol.min.js"></script>
    <script type="text/javascript" src="https://componentes.cnig.es/api-core/js/configuration.js"></script>
    <style>
        html,
        body {
            margin: 0;
            padding: 0;
            height: 100%;
        }
    </style>
</head>
<body>
    <div id="map"></div>
    <script type="text/javascript">
        function mifuncion(json) {
            var mapajs = json;
            mapajs.addControls(['scale', 'location']);
        }
    </script>
    <script src="https://componentes.cnig.es/api-core/api/js?container=map&callback=mifuncion">
    </script>
</body>
</html>
```
### Ejemplos
**Visualizador de ejemplo**: https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/ejemploVisualizador01.html
**Visualizador base**: https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/visualizadorBase01.html
