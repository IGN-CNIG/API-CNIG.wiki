### **Diálogos**  
Permite crear diálogos modales de tres tipos: informativos, de error o de éxito de operación:  
```javascript  
M.dialog.info('Mensaje informativo'); // color azul
M.dialog.error('Mensaje de error'); // color rojo
M.dialog.success('Mensaje de éxito'); // color verde
```
Cada tipo de diálogo tiene asociado un color diferente, y se cierran cuando el usuario pincha el botón de aceptar.

Ejemplo de uso:
```javascript  
mapa.on(M.evt.CLICK, (m) => {
  M.dialog.info('Se ha pulsado en el mapa');
})
```
Resultado: se mostrará un dialog de tipo info en la pantalla con el texto 'Se ha pulsado en el mapa'.
***
  
### **Popups**  
El mapa dispone de un objeto Popup que puede gestionarse de la siguiente manera:  
```javascript  
// Acceso
const popup = mapajs.getPopup();
// Eliminación
mapajs.removePopup();
```
Para construirlo, necesitamos una pestaña con el contenido y unas coordenadas para añadirlo al mapa.

Ejemplo de uso:
```javascript  
// Creamos un objeto tab 
  const featureTabOpts = {
    'icon': 'g-cartografia-pin', // icono para mostrar en la pestaña
    'title': 'Título de la pestaña', // título de la pestaña
    'content': 'Código html que se quiere mostrar en la pestaña' // contenido para mostrar
  };
  // Creamos el Popup y le añadimos la pestaña
  popup = new M.Popup();
  popup.addTab(featureTabOpts);
  // Finalmente se añade al mapa, especificando las Coordenadas
  mapajs.addPopup(popup, [240829,4143088]);

```
Resultado: mostrará un popup en las coordenadas indicadas con el contenido indicado.
Un popup puede tener tantas pestañas como se desee. Ejemplo añadiendo una pestaña más al popup anterior:
```javascript 
  popup.addTab({
    'icon': 'g-cartografia-pin',
    'title': 'Título de la pestaña 2',
    'content': 'Código html que se quiere mostrar en la pestaña 2'
  });
``` 
Resultado: al tener más de 1 pestaña se mostrará tantas pestañas como tiene el popup añadida con sus iconos corresponientes, así como cada contenido en cada una de ellas.

***
### **Remote**

La API incluye un mecanismo para realizar peticiones AJAX, haciendo uso de proxy si este está configurado, evitando de esta forma tener que escribir todo el código para hacer la petición o tener que hacer uso de más librerías que facilitan esta tarea.

En el siguiente ejemplo se realiza una petición GET a catastro cuando se hace click en el mapa en las coordenadas devueltas por el evento click.
```javascript
mapa.on(M.evt.CLICK, (e) => {   
   //Hacemos una peticón get con M.remote
   M.remote.get("http://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR",
     {'SRS':mapa.getProjection().code,
      'Coordenada_X':e.coord[0],
      'Coordenada_Y':e.coord[1]}
   ).then(function(res){
  	M.dialog.info(res.text);
  });
});
```
***
### **Formateador WKT**

La API incluye un formateador WKT para pasar de features a WKT y viceversa.

Ejemplo para transformar Feature a WKT:
```javascript
// constructor
const formatter = new M.format.WKT();


/**
 * Feature para servir de ejemplo de uso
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
const wkt1 = formatter.write(f1, { dataProjection: 'EPSG:3857', featureProjection: 'EPSG:4326' });
```

Ejemplo para transformar WKT a Feature:
Una vez realizada la transformación se puede añadir el/los feature/s a una capa.

```javascript
// constructor
const formatter = new M.format.WKT();

/**
 * WKT de ejemplo 
 */
const wktEj = "POLYGON ((35 10, 45 45, 15 40, 10 20, 35 10),(20 30, 35 35, 30 20, 20 30))";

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
const feature = formatter.read(wktEj, { dataProjection: 'EPSG:3857', featureProjection: 'EPSG:4326' });

```

Ejemplo para pasar una lista de Features a WKTCollection:

```javascript
// constructor
const formatter = new M.format.WKT();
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
const wktCollection = formatter.writeCollection([feature1, feature2], { 
  dataProjection: 'EPSG:3857', 
  featureProjection: 'EPSG:4326' 
});
```

Ejemplo para pasar de WKTCollection a M.Feature:


```javascript
// constructor

const formatter = new M.format.WKT();

/**
 * WKT de ejemplo 
 */
const wktEj2 = "GEOMETRYCOLLECTION (POINT (40 10),LINESTRING(10 10, 20 20, 10 40),
POLYGON((40 40, 20 45, 45 30, 40 40)))";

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
const feature = formatter.readCollection(wktEj2, { 
  dataProjection: 'EPSG:3857', 
  featureProjection: 'EPSG:4326' 
});

```