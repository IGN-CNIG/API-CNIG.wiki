# M.control.backgroundlayers

Control que añade tantos botones al mapa como capas base haya, y permite cambiar la capa base.

## Dependencias

- apiign-1.0.0.ol.min.js
- apiign-1.0.0.ol.min.css

## Parámetros

**map**: Mapa actual.

**idLayer**: Identificador de la capa base que se muestra al inicio. Por defecto, 0.

**visible**: Indica si la capa base es visible. Por defecto, *true*.

## Ejemplo de uso

```
        const map = M.map({
            container: 'mapjs',
            controls: ['backgroundlayers'],
        });
```

