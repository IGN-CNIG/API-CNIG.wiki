### **Diálogos**  
API-CNIG permite crear cuadros de diálogo modales que aparecen superpuestos a toda la página actual y que se cierran cuando el usuario pincha en el botón de aceptar. Existen tres tipos de diálogos: **informativos**, de **error** o de **éxito** de operación.

Cada diálogo tiene asociado un color diferente (info: azul, error: rojo, success: verde), y permite utilizar los siguientes parámetros: 

* **message:** Mensaje que se mostrará en el diálogo.
* **title:** Título del diálogo. Por defecto, su valor será INFORMACIÓN/ERROR/ÉXITO dependiendo del tipo del diálogo.
* **order:** Indica el orden (para acceder mediante la tabulación) de accesibilidad del diálogo creado.
 
```javascript  
// Diálogo de tipo info de color azul con el mensaje "Mensaje informativo".
M.dialog.info('Mensaje informativo'); 
// Diálogo de tipo error de color rojo con el mensaje "Mensaje de error".
M.dialog.error('Mensaje de error');
// Diálogo de tipo success de color verde con el mensaje "Mensaje de éxito".
M.dialog.success('Mensaje de éxito');
// Diálogo de tipo info con el mensaje "Mensaje informativo" y título "Diálogo informativo".
M.dialog.info('Mensaje informativo', 'Diálogo informativo');
// Diálogo de tipo error con el mensaje "Mensaje de error", título "Diálogo de error" y orden 1.
M.dialog.info('Mensaje de error', 'Diálogo de error', 1);
```

Ejemplo de uso:
```javascript  
// Al hacer click sobre el mapa se mostrará un diálogo de tipo info 
// con el mensaje 'Se ha pulsado en el mapa'.
mapa.on(M.evt.CLICK, (m) => {
  M.dialog.info('Se ha pulsado en el mapa');
});
```
***

### **Toasts**
API-CNIG también permite crear notificaciones que solo se muestran durante un determinado tiempo cuando se realiza una operación. También pueden cerrarse cuando el usuario pulsa en el botón de cerrar. Existen cuatro tipos de *toasts*: **informativos**, de **error**, de **éxito** o de **aviso** de operación.

Cada *toast* tiene asociado un color y un icono diferente (info: azul, error: rojo, success: verde, warning: amarillo), y permite utilizar los siguientes parámetros:

* **message:** Mensaje que se mostrará en el *toast*.
* **order:** Indica el orden (para acceder mediante la tabulación) de accesibilidad del *toast* creado. Por defecto, 300.
* **time:** Tiempo de aparición del *toast*. Por defecto, 4000 (4 segundos).

```javascript  
// Toast de tipo info de color azul con el mensaje "Notificación informativa".
M.toast.info('Notificación informativa'); 
// Toast de tipo error de color rojo con el mensaje "Notificación de error".
M.toast.error('Notificación de error');
// Toast de tipo warning de color amarillo con el mensaje "Notificación de aviso".
M.toast.warning('Notificación de aviso');
// Toast de tipo success de color verde con el mensaje "Notificación de éxito".
M.toast.success('Notificación de éxito');
// Toast de tipo info con el mensaje "Notificación informativa", orden 1 y duración de 6 segundos.
M.toast.info('Notificación informativa', 1, 6000); 
// Toast de tipo error con el mensaje "Notificación de error" y duración de 8 segundos.
M.toast.error('Notificación de error', null, 8000);
```

Ejemplo de uso:
```javascript  
// Al hacer click sobre el mapa se mostrará una notificación durante 4 segundos de tipo info 
// con el mensaje 'Se ha pulsado en el mapa'.
mapa.on(M.evt.CLICK, (m) => {
  M.toast.info('Se ha pulsado en el mapa');
});
```

***

### **Desplazamiento plugins**
API-CNIG incluye en el módulo M/utils el método *draggabillyPlugin* para el desplazamiento de cualquier plugin sobre el mapa. Este método utiliza la librería de javascript [Draggabilly](https://draggabilly.desandro.com/) que añade la clase '_.is-pointer-down_' cuando el usuario presiona el cursor sobre el elemento y '_.is-dragging_' cuando el elemento empieza a arrastrarse.

*draggabillyPlugin* consta de los siguientes parámetros:
* **panel**: Panel del plugin.
* **handleEl**: Elemento o selector en el que comienza la interacción del arrastre (Identificador).

> :bulb: <a> Se recomienda utilizar el título del panel como elemento o selector de arrastre puesto que el plugin puede contener botones y eventos e interferir en su funcionamiento. </a>

En el siguiente ejemplo, creamos un plugin cerrado de entrada y llamamos al método *draggabillyPlugin*, pero el desplazamiento del plugin no se activará hasta que se abra.
```javascript
// Creamos el plugin
const infocoord = new M.plugin.Infocoordinates({
  collapsed: true
});
// Añadimos el plugin al mapa
map.addPlugin(infocoord);
// Activamos el desplazamiento del plugin 
M.utils.draggabillyPlugin(infocoord.panel_, '#titleInfo');
```

En este caso, al estar abierto de entrada podemos arrastrar directamente el plugin.   
```javascript
// Creamos el plugin
const infocoord = new M.plugin.Infocoordinates({
  collapsed: false
});
// Añadimos el plugin al mapa
map.addPlugin(infocoord);
// Activamos el desplazamiento del plugin 
M.utils.draggabillyPlugin(infocoord.panel_, '#titleInfo');
```
En los ejemplos anteriores, el plugin es colapsable por lo que al cerrarlo volverá a su posición inicial. 

En este ejemplo, creamos un plugin no colapsable y llamamos a *draggabillyPlugin* pudiendo mover el plugin directamente, pero este no volverá a su posición inicial automáticamente.
```javascript
// Creamos el plugin
const infocoord = new M.plugin.Infocoordinates({
  collapsible: false
});
// Añadimos el plugin al mapa
map.addPlugin(infocoord);
// Activamos el desplazamiento del plugin 
M.utils.draggabillyPlugin(infocoord.panel_, '#titleInfo');
```

***
  
### **Popups**  
Los *popups* representan bocadillos, asociados a unas coordenadas, que ofrecen información al usuario, por ejemplo cuando se pincha en un punto del mapa donde existe información vectorial. Este objeto puede gestionarse de la siguiente manera:  

```javascript  
// Obtenemos objeto Popup añadido al mapa
const popup = mapa.getPopup();
// Eliminamos popup del mapa
mapa.removePopup();
```
Para construir un *popup*, necesitamos una pestaña con el contenido y unas coordenadas para añadirlo al mapa.

```javascript  
// Creamos un objeto Tab (pestaña)
const featureTabOpts = {
  'icon': 'g-cartografia-pin', // icono para mostrar en la pestaña
  'title': 'Título de la pestaña', // título de la pestaña
  'content': 'Código html que se quiere mostrar en la pestaña' // contenido para mostrar
};
// Creamos el Popup
popup = new M.Popup();
// Añadimos la pestaña al popup
popup.addTab(featureTabOpts);
// Finalmente se añade al mapa, especificando las coordenadas
mapa.addPopup(popup, [240829,4143088]);
```
El anterior ejemplo, mostrará un *popup* en las coordenadas indicadas con el contenido indicado.

Un *popup* puede tener tantas pestañas como se desee. En el siguiente ejemplo, vamos a añadir una pestaña más al *popup* anterior:
```javascript 
// Creamos una nueva pestaña
const featureTabOpts2 = {
  'icon': 'g-cartografia-pin', // icono para mostrar en la pestaña
  'title': 'Título de la pestaña 2', // título de la pestaña
  'content': 'Código html que se quiere mostrar en la pestaña 2' // contenido para mostrar
};
// Añadimos la nueva pestaña al popup anterior
popup.addTab(featureTabOpts2);
``` 
Al tener más de una pestaña se muestran tantas como tenga el *popup* añadiéndolas con sus iconos, títulos y contenidos correspondientes en cada una de ellas.

Ejemplo de uso:
```javascript
// Al hacer click sobre el mapa se mostrará un popup con el
// contenido 'Se ha hecho click en las coordenadas...' indicando
// las coordenadas devueltas por el evento click.
mapa.on(M.evt.CLICK, (m) => {
  // Creamos la pestaña
  const featureTabOpts = {
    'icon': 'g-cartografia-pin', // icono para mostrar en la pestaña
    'title': 'Título de la pestaña', // título de la pestaña
    'content': `Se ha hecho click en las coordenadas ${m.coord}` // contenido para mostrar
  };
  // Creamos el popup
  popup = new M.Popup();
  // Añadimos la pestaña al popup
  popup.addTab(featureTabOpts);
  // Añadimos el popup en las coordenadas devueltas por el evento click
  mapa.addPopup(popup, m.coord);
});
```

***
### **Remote**

API-CNIG incluye un mecanismo para realizar peticiones AJAX tanto GET como POST, haciendo uso de un proxy si este está configurado, evitando de esta forma tener que escribir todo el código para hacer la petición o tener que hacer uso de más librerías que faciliten esta tarea.

En el siguiente ejemplo se mostrará un diálogo de tipo informativo al realizar una petición GET a catastro cuando se hace click en el mapa en las coordenadas devueltas por el evento click.
```javascript
mapa.on(M.evt.CLICK, (e) => {
  // Hacemos una petición get con M.remote indicando la URL de catastro y los parámetros a enviar
  M.remote.get("http://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR",
    {
      'SRS': mapa.getProjection().code,
      'Coordenada_X': e.coord[0],
      'Coordenada_Y': e.coord[1]
    }
  ).then(function (res) {
    // Muestra un diálogo informativo con el resultado de la petición get
    M.dialog.info(res.text);
  });
});
```
***
### **Formateador WKT**

La API incluye un formateador WKT para pasar de features a WKT y viceversa.

Para transformar un objeto geográfico (*Feature*) a WKT utilizamos el método *write* que cuenta con los siguientes parámetros:
* **feature:** Objeto geográfico a transformar en formato WKT.
* **options:** Opciones de la transformación (opcional). Realizar la reproyección no es obligatorio, es decir, si no se le pasa el objeto de opciones el WKT será devuelto en la proyección original.
  - **dataProjection:** Proyección de destino. 
  - **featureProjection:** Proyección de origen.

```javascript
// Creamos el constructor del formateador
const formatter = new M.format.WKT();

// Creamos el Feature (objeto geográfico) a transformar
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

// Pasamos de M.Feature a WKT
// Si queremos realizar la reproyección tanto dataProjection como featureProjection son obligatorios
const wkt1 = formatter.write(f1, { dataProjection: 'EPSG:3857', featureProjection: 'EPSG:4326' });
```

Para realizar la transformación de WKT a un objeto geográfico (*Feature*) se utiliza el método *read*. Incluye los siguientes parámetros:
* **wkt:** WKT a transformar en objeto geográfico.
* **options:** Opciones de la transformación (opcional). Si no se pasa como parámetro el objeto de opciones, el feature será devuelto en la proyección original, por lo tanto no se realizará la reproyección.
  - **dataProjection:** Proyección de destino.
  - **featureProjection:** Proyección de origen.

Una vez realizada la transformación se puede añadir el/los feature/s a una capa.

```javascript
// Creamos el constructor
const formatter = new M.format.WKT();

// WKT de ejemplo
const wktEj = "POLYGON ((35 10, 45 45, 15 40, 10 20, 35 10),(20 30, 35 35, 30 20, 20 30))";

// Pasamos de WKT a Feature
// En caso de querer reproyectar tanto dataProjection como featureProjection son obligatorios.
const feature = formatter.read(wktEj, { dataProjection: 'EPSG:3857', featureProjection: 'EPSG:4326' });
```

En caso de querer pasar una lista de Features (objetos geográficos) a WKTCollection utilizamos el método *writeCollection* con los siguientes parámetros:
* **Array<M.Feature>:** Lista de objetos geográficos a transformar en WKTCollection.
* **options:** Opciones de la transformación (opcional). Al igual que en los métodos anteriores si no se le pasa el objeto de opciones el WKTCollection será devuelto en la proyección original.
  - **dataProjection:** Proyección de destino.
  - **featureProjection:** Proyección de origen.

```javascript
// Creamos el constructor
const formatter = new M.format.WKT();

// Creamos primer feature (objeto geográfico) a transformar
const feature1 = new M.Feature('id1', {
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

// Creamos segundo feature (objeto geográfico) a transformar
const feature2 = new M.Feature('id2', {
  "type": "Feature",
  "properties": {},
  "geometry": {
    "type": "Point",
    "coordinates": [
      -2.3421134,
      40.33453245521455
    ]
  }
});

// Pasamos una lista de features a WKTCollection
// En caso de querer reproyectar tanto dataProjection como featureProjection son obligatorios
const wktCollection = formatter.writeCollection([feature1, feature2], { 
  dataProjection: 'EPSG:3857', 
  featureProjection: 'EPSG:4326' 
});
```

Para pasar de WKTCollection a una lista de features se utiliza el método *readCollection* con los siguientes parámetros:
* **WKTCollection:** WKTCollection a transformar en una lista de objetos geográficos.
* **options:** Opciones de la transformación (opcional). Si no se le pasa el objeto de opciones el Array<M.Feature> será devuelto en la proyección original.
  - **dataProjection:** Proyección de destino.
  - **featureProjection:** Proyección de origen.

```javascript
// Creamos el constructor
const formatter = new M.format.WKT();

// WKTCollection de ejemplo
const wktEj2 = "GEOMETRYCOLLECTION (POINT (40 10),LINESTRING(10 10, 20 20, 10 40),POLYGON((40 40, 20 45, 45 30, 40 40)))";

// Pasamos de WKTCollection a M.Feature
// En caso de querer reproyectar tanto dataProjection como featureProjection son obligatorios
const feature = formatter.readCollection(wktEj2, { 
  dataProjection: 'EPSG:3857', 
  featureProjection: 'EPSG:4326' 
});
```