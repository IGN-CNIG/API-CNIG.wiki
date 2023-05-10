# M.control.BackgroundLayers

Control que añade tantos botones al mapa como capas base haya, y permite cambiar la capa base.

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

Este control no recibe parámetros.

# Ejemplo de uso

```
        const map = M.map({
            container: 'mapjs',
            controls: ['backgroundlayers'],
        });
```

