# Guía de desarrollo de plugins  

**Requisitos e instalación de dependencias**: Node.js (version >=8.x.x)

Existe una [herramienta para crear la estructura base del plugin](https://www.npmjs.com/package/api-cnig-create-plugin), se instala con el comando `npm install -g api-cnig-create-plugin@latest .` 

Con el "flag" -g realizamos la instalación de forma global para disponer de la herramienta en cualquier parte de nuestro equipo. En el caso de no tener disponible npm a nivel global, se tendrá que hacer `npm init` dentro de la carpeta en la que queramos crear el plugin y posteriormente realizar el comando `npm install api-cnig-create-plugin@latest .`.

Para crear el plugin base se tiene que ejecutar el comando `api-cnig-create-plugin`, solicitará el nombre del plugin, así como la versión de API-CORE sobre la que se desee trabajar. También nos preguntará si queremos que se instalen automáticamente las dependencias del plugin.

👉 Para la guía de desarrollo, supondremos que hemos proporcionado el nombre de 'miPlugin'

Creará la estructura de directorios y los ficheros necesarios para la construcción de un plugin dentro de una carpeta con el nombre 'miplugin' en el lugar donde se haya ejecutado la herramienta. Este plugin es autocontenido y ya contiene los scripts de pruebas y compilación, e incluye una funcionalidad básica de ejemplo 'Hola mundo'.

En este punto, deberemos desarrollar la funcionalidad específica de nuestro plugin. 

Usando el comando `npm install` y `npm start` para empezar el desarrollo.

Para generar el plugin compilado se ejecutará el comando `npm run build`.

Al ejecutar el comando `npm start` automáticamente se nos abrirá el test de desarrollo y si se quiere acceder al test de producción se tendrá que cambiar la URL en el navegador apuntando al fichero `prod.html` (es necesario que el plugin este compilado antes).

Se tiene que tener en cuenta los requisitos de desarrollo sobre la fachada y la implementación.

**Fachada e implementación**

En el desarrollo son importantes los conceptos de fachada e implementación. Uno de los objetivos del API es independizar en medida de lo posible los desarrollos funcionales de las librerías de mapas en la que se apoyan ([OpenLayers](https://openlayers.org/), [leaflet](https://leafletjs.com/), etc.), de modo que adaptar un desarrollo a una nueva librería de mapas implique rehacer la menor parte posible.

El API presenta una fachada común a todas las implementaciones con la que el desarrollador podrá realizar la mayoría de acciones. Bajo esta fachada están las distintas implementaciones que realizan las acciones concretas con las librerías en las que se basan.

Por tanto, a la hora de desarrollar un plugin es muy importante llevar a cabo todas las operaciones independientes de la librería de mapas base a la fachada del mismo, y dejar en la implementación las acciones que sí están ligadas a la librería base.

**Estructura del proyecto/plugin**
```any
/
├── src 📁                  # Código fuente.
    ├── facade     # Fachada.
    ├── impl       # Implementación.
    ├── templates  # Plantilla handlebars.
    ├── api.json   # Definición del plugin por API-REST
    ├── index.json # Punto de entrada.
├── task 🌈                 # Crea el punto de entrada, index.js
├── test 📦                 # Código test.
├── webpack-config 🏗️       # Configuración de Webpack.
├── .eslintrc 👓            # Configuración del ESLint.
├── .gitignore 💾           # Archivos ignorados por Git.
├── LICENSE 📋              # Licencia.
└── ...
```
**Referencias**  
Por último destacar que, como complemento a esta guía, el desarrollador siempre tendrá de referencia el código fuente de los plugins ya desarrollados: ../wiki/Plugins

# Guía de desarrollo de proyectos
La API-CNIG no obliga a utilizar ningún framework o librería para desarrollar proyectos, para su utilización se tendrá que importar los [CDN necesarios](https://github.com/IGN-CNIG/API-CNIG/wiki/1.5.-Primeros-pasos) para su utilización. 

## Desarrollo de proyectos con React
Los visualizadores que realiza el CNIG con la API-CORE utilizan esta librería "[React](https://es.reactjs.org/)". Es una librería _open source_ para crear interfaces de usuarios. Para desarrollar con esta librería se tendrá que importar los CDN en el archivo index.html que se encuentra en la carpeta public. Con esto se podrá utilizar la API-CORE dentro de la carpeta src.

Para el desarrollo en local se utilizará el comando `npm start` o `npm run start`, este comando levanta un servidor de desarrollo.

Para compilar el proyecto se utilizará `npm run build`, en el caso de utilizar Maven se usará `mvn clean package`. 
