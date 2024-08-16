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
```bash
    cd ./prueba
```

5./ Ejecutamos el comando de instalación y levantado del servidor 
```bash
    npm i
    npm start
```

En el caso de dar el error: SyntaxError: Unexpected token '??='. Hay que subir la versión de nodeJS a la v16.20.2

En el caso de dar algún error de Eslint o webpack, vamos a realizar los siguientes pasos:

> > 5.1 Copiamos desde, por ejemplo, el plugin modal, el archivo package.json y lo pegamos en nuestra carpeta del plugin «prueba», modificando el nombre, versión y descripción

> > 5.2 Copiamos desde, por ejemplo, el plugin modal, la carpeta webpack-config y lo pegamos en nuestra carpeta del plugin «prueba/webpack-config».

> > 5.3 Ejecutamos:
> > ```bash
> >     npm run fix
> > ```

> > 5.4 En el caso de dar el error: Unexpected use of file extension "json" for "../../api.json". En el archivo api-ign-js/src/plugins/modal/src/facade/js/modal.js hay que modificar la línea "import api from '../../api.json';" por "import api from '../../api';"

> > 5.5 Volvemos al punto 5.







