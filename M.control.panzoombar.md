# M.control.panzoombar

Control que añade una barra de desplazamiento para acercarse/alejarse del mapa.

## Dependencias

- apiign-1.0.0.ol.min.js
- apiign-1.0.0.ol.min.css

## Parámetros

**vendorOptions**. Objeto con opciones de OpenLayers.
  - *className*: clase css del control (por defecto 'ol-zoomslider').
  - *duration*: duración de la animación en milisegundos (por defecto 200).
  - *render*: función llamada cuando el control se debe volver a renderizar, se llama en un callback de requestAnimationFrame.

## Ejemplo de uso

```
        const map = M.map({
            container: 'mapjs',
            controls: ['panzoom'],
        });
```