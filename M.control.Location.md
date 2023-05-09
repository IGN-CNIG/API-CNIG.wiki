# M.control.Location

Control que añade un botón de centrado del mapa en la ubicación del usuario.

# Dependencias

Para que el control funcione correctamente es necesario importar las siguientes dependencias en el documento html:

- **configuration.js**
- **apiign.ol.min.js**
- **apiign.ol.min.css**

```html
 <link href="https://componentes.cnig.es/api-core/assets/css/apiign.ol.min.css" rel="stylesheet" />
 <script type="text/javascript" src="https://componentes.cnig.es/api-core/js/apiign.ol.min.js"></script>
 <script type="text/javascript" src="https://componentes.cnig.es/api-core/js/configuration.js"></script>
```


# Parámetros

- **tracking**: Indica si se desea posicionamiento continuo (true|false). Por defecto, *true*.

- **highAccuracy**: Indica si se desea alta precisión  (true|false). Por defecto, *false*.


# Ejemplo de uso

```
        const map = M.map({
            container: 'mapjs',
            controls: ['location*true*false'],
        });
```
_Aclaración_. 
El orden de los parámetros es:

```controls: ['location*tracking*highAccuracy']```
