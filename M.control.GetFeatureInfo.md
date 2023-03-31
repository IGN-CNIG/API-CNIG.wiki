# M.control.GetFeatureInfo

Control que añade la herramienta de consulta de información sobre capas WMS y WMTS a través de su servicio getFeatureInfo.

## Dependencias

- apiign-1.0.0.ol.min.js
- apiign-1.0.0.ol.min.css

## Parámetros

**activated**: Indica si está activado o desactivado. Por defecto, *true*.

Importante: Este parámetro es recomendable dejarlo con valor true ya que al ser un control que no posee interfaz un usuario no tendría posibilidad de activarlo en caso de tener como valor false.


## Ejemplo de uso

```
        const map = M.map({
            container: 'mapjs',
            controls: ['getfeatureinfo'],
        });
```
