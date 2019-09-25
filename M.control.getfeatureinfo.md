# M.control.getfeatureinfo

Control que añade la herramienta de consulta de información sobre capas WMS y WMST a través de su servicio getFeatureInfo.

## Dependencias

- apiign-1.0.0.ol.min.js
- apiign-1.0.0.ol.min.css

## Parámetros

**activated**: Indica si está activado o desactivado. Por defecto, *true*.

## Ejemplo de uso

```
        const map = M.map({
            container: 'mapjs',
            controls: ['getfeatureinfo'],
        });
```
