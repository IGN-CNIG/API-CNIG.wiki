# M.control.Location

Control que añade un botón de centrado del mapa en la ubicación del usuario.

## Dependencias

- apiign-1.0.0.ol.min.js
- apiign-1.0.0.ol.min.css

## Parámetros

**tracking**: Indica si se desea posicionamiento continuo. Por defecto, *true*.

**highAccuracy**: Indica si se desea alta precisión. Por defecto, *false*.

## Ejemplo de uso

```
        const map = M.map({
            container: 'mapjs',
            controls: ['location*true*false'],
        });
```

