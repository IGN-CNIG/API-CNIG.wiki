**Diálogos**  
Permite crear diálogos modales de tres tipos: informativos, de error o de éxito de operación:  
```javascript  
M.dialog.info('Mensaje informativo'); // color azul
M.dialog.error('Mensaje de error'); // color rojo
M.dialog.success('Mensaje de éxito'); // color verde
```
Cada tipo de diálogo tiene asociado un color diferente, y se cierran cuando el usuario pincha el botón de aceptar. Además, devuelven un **promise** para poder manipularlo, como por ejemplo controlar el momento en que el usuario lo pinche, si así se desea:  

```javascript  
M.dialog.info('Mensaje informativo').then(function(){
	$(".m-dialog button").addEventListener("click",function(){
  	alert("botón de diálogo pinchado");
  });
```
***
  
**Popups**  
El mapa dispone de un objeto Popup que puede gestionarse de la siguiente manera:  
```javascript  
// Acceso
const popup = mapajs.getPopup();
// Eliminación
mapajs.removePopup();
```
Para construirlo, necesitamos una pestaña con el contenido, y unas coordenadas para añadirlo al mapa:  
```javascript  
// Creamos un objeto tab 
  const featureTabOpts = {
    'icon': 'g-cartografia-pin',
    'title': 'Título de la pestaña',
    'content': 'Código html que se quiere mostrar en la pestaña'
  };
  // Creamos el Popup y le añadimos la pestaña
  popup = new M.Popup();
  popup.addTab(featureTabOpts);
  // Finalmente se añade al mapa, especificando las Coordenadas
  mapajs.addPopup(popup, [240829,4143088]);
});
```
Un popup puede tener tantas pestañas como se desee.  

***
**Remote**

El API incluye un mecanismo para realizar peticiones AJAX, haciendo uso de proxy si este está configurado, evitando de esta forma tener que escribir todo el código para hacer la petición o tener que hacer uso de más librerías que facilitan esta tarea.

```javascript
//Creamos el mapa
const mapajs = M.map({
  container: "map",
  wmcfiles: ["cdau"]
});

mapajs.getMapImpl().on('click',function(e){

//Hacemos una peticón get con M.remote
  M.remote.get("http://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR",
{'SRS':mapajs.getProjection().code,
'Coordenada_X':e.coordinate[0],
'Coordenada_Y':e.coordinate[1]}).then(function(res){
  	alert(res.text);
  });
});
```
***
**Formateador WKT**

El API incluye un formateador WKT para pasar de features a WKT y viceversa. Se pasa a explicar la api:

```javascript
// constructor

const formatter = new M.format.WKT();

/**
 * Features para servir de ejemplo de uso
 *
 */
const f1 = new M.Feature('id1', {
  "type": "Feature",
  "properties": {},
  "geometry": {
    "type": "Point",
    "coordinates": [
      -4.5703125,
      37.16031654673677
    ]
  }
});

const f2 = new M.Feature('id2', {
  "type": "Feature",
  "properties": {},
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [
        [
          -7.3828125,
          39.095962936305476
        ],
        [
          1.0546875,
          39.90973623453719
        ],
        [
          -4.21875,
          46.31658418182218
        ],
        [
          -7.3828125,
          39.095962936305476
        ]
      ]
    ]
  }
});

/**
 * WKT's de ejemplo 
 */
const wktEj = "POLYGON ((35 10, 45 45, 15 40, 10 20, 35 10),(20 30, 35 35, 30 20, 20 30))";
const wktEj2 = "GEOMETRYCOLLECTION (POINT (40 10),LINESTRING(10 10, 20 20, 10 40),
POLYGON((40 40, 20 45, 45 30, 40 40)))";

/**
 * Metodo write: Pasar de M.Feature a WKT
 * Parametros: (M.feature, options)
 * options:
 *  - dataProjection: Es la proyección destino
 *  - featureProjection: Es la proyeccion de origen
 * Realizar la reproyección no es algo obligatorio, si no se le pasa el
 * objeto de opciones el WKT sera devuelto en la proyeccion original.
 * Pero en caso de querer reproyectar tanto dataProjection como featureProjection 
 * son obligatorios.
 * 
 */ 
const wkt1 = format.write(f1, { dataProjection: 'EPSG:3857', featureProjection: 'EPSG:4326' });

/**
 * Metodo writeCollection: Version de método write para una lista de M.Feature
 * Parametros: (array<M.feature>, options)
 * options:
 *  - dataProjection: Es la proyección destino
 *  - featureProjection: Es la proyeccion de origen
 * Realizar la reproyección no es algo obligatorio, si no se le pasa el
 * objeto de opciones el WKT sera devuelto en la proyeccion original.
 * Pero en caso de querer reproyectar tanto dataProjection como featureProjection 
 * son obligatorios.
 */
const wktCollection = format.writeCollection([f1, f2], { 
  dataProjection: 'EPSG:3857', 
  featureProjection: 'EPSG:4326' 
});

/**
 * Metodo read: Pasar de WKT a M.Feature
 *  Parametros: (wkt, options)
 * options:
 *  - dataProjection: Es la proyección destino
 *  - featureProjection: Es la proyeccion de origen
 * Realizar la reproyección no es algo obligatorio, si no se le pasa el
 * objeto de opciones el WKT sera devuelto en la proyeccion original.
 * Pero en caso de querer reproyectar tanto dataProjection como featureProjection 
 * son obligatorios.
 */
const feature = format.read(wktEj, { dataProjection: 'EPSG:3857', featureProjection: 'EPSG:4326' });

/**
 * Metodo readColec: Pasar de WKTCollection a M.Feature
 *  Parametros: (wktCollection, options)
 * options:
 *  - dataProjection: Es la proyección destino
 *  - featureProjection: Es la proyeccion de origen
 * Realizar la reproyección no es algo obligatorio, si no se le pasa el
 * objeto de opciones el WKT sera devuelto en la proyeccion original.
 * Pero en caso de querer reproyectar tanto dataProjection como featureProjection 
 * son obligatorios.
 */
const feature = format.readCollection(wktEj2, { 
  dataProjection: 'EPSG:3857', 
  featureProjection: 'EPSG:4326' 
});
