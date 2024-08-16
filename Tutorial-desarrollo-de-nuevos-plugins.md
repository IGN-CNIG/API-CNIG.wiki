### ! Página en desarrollo

En esta página vamos a ver paso a paso cómo crear un nuevo plugin, partiendo de tener en nuestro repositorio personal un _fork_ de API-CNIG.

1./ Nos dirigimos a la carpeta plugins:
```bash
    cd API-CNIG/api-ign-js/src/plugins/
```

2./ Hacemos la instalación del paquete npm que nos ayudará a crear el plugin
```bash
    npm i api-cnig-create-plugin
```

3./ Lanzamos el comando para crear la estructura del plugin
```bash
    npx api-cnig-create-plugin
```

Este comando nos pedirá el nombre del plugin y si queremos instalar las dependencias npm útiles para el desarrollo de plugins. Para el ejemplo, usaremos el nombre «prueba» para el plugin.

4./ Nos vamos a la carpeta del plugin:

1./ Nos dirigimos a la carpeta plugins:
```bash
    cd ./prueba
```

