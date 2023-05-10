# M.control.GetFeatureInfo

Control que añade la herramienta de consulta de información sobre capas WMS y WMTS a través de su servicio getFeatureInfo.

# Dependencias

Para que el control funcione correctamente es necesario importar las siguientes dependencias en el documento html:

- **apiign.ol.min.css**
- **apiign.ol.min.js**
- **configuration.js**

```html
<link href="https://componentes.cnig.es/api-core/assets/css/apiign.ol.min.css" rel="stylesheet" />
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/apiign.ol.min.js"></script>
<script type="text/javascript" src="https://componentes.cnig.es/api-core/js/configuration.js"></script>
```
# Parámetros

**activated**: Indica si está activado o desactivado. Por defecto, *true*.

Importante: Este parámetro es recomendable dejarlo con valor true ya que al ser un control que no posee interfaz un usuario no tendría posibilidad de activarlo en caso de tener como valor false.


# Ejemplo de uso

```
        const map = M.map({
            container: 'mapjs',
            controls: ['getfeatureinfo'],
        });
```
