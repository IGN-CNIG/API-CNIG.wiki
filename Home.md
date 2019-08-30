h1. Primeros pasos

Para añadir un mapa básico a tu página web, realiza los siguientes pasos:

1.- Importa los siguientes ficheros en tu html:

<!-- fichero estilos -->
<link href="https://URL_API-IGN_CNIG/assets/css/apiign-x.y.z.ol.min.css" rel="stylesheet" />

<!-- ficheros javascript -->
<script type="text/javascript" src="https://URL_API-IGN_CNIG/js/apiign-x.y.z.ol.min.js"></script>
<script type="text/javascript" src="https://URL_API-IGN_CNIG/js/configuration-x.y.z.js"></script>

Donde x.y.z es el número de la versión a integrar. La versión más reciente es la 1.0.0

2.- Añade un elemento div donde quieras que se muestre el mapa, asignándole un id:

<div id="map"></div>

3.- Crea el mapa mediante la siguiente instrucción javascript, especificando el id del div que hemos creado:

mapajs = M.map({
   container:"map"
});

Como no hemos especificado qué datos o capas queremos ver, por defecto el API-IGN muestra el Callejero del IGN, consulta otras secciones de esta wiki para ver cómo cambiarlo y mostrar la información geográfica que quieras
