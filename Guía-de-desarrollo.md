# Guía de desarrollo de plugins

Existe una [herramienta para crear la estructura base del plugin](https://www.npmjs.com/package/api-cnig-create-plugin), se instala con el comando `npm install -g api-cnig-create-plugin@latest .` 

Para crear el plugin base se tiene que ejecutar el comando `api-cnig-create-plugin` donde se nos requerirá un nombre para el mismo.

Usando el comando `npm install` y `npm start` para empezar el desarrollo.

Para generar el plugin compilado se ejecutará el comando `npm run build`.

Al ejecutar el comando `npm start` automáticamente se nos abrirá el test de desarrollo y si se quiere acceder al test de producción se tendrá que cambiar la URL en el navegador apuntando al fichero `prod.html` (es necesario que el plugin este compilado antes).

Se tiene que tener en cuenta los requisitos de desarrollo sobre la fachada y la implementación.

**Fachada e implementación**

En el desarrollo son importantes los conceptos de fachada e implementación. Uno de los objetivos del API es independizar en medida de lo posible los desarrollos funcionales de las librerías de mapas en la que se apoyan (open layers, leaflet, etc.), de modo que adaptar un desarrollo a una nueva librería de mapas implique rehacer la menor parte posible.

El API presenta una fachada común a todas las implementaciones con la que el desarrollador podrá realizar la mayoría de acciones. Bajo esta fachada están las distintas implementaciones que realizan las acciones concretas con las librerías en las que se basan.

Por tanto, a la hora de desarrollar un plugin es muy importante llevar a cabo todas las operaciones independientes de la librería de mapas base a la fachada del mismo, y dejar en la implementación las acciones que sí están ligadas a la librería base.

Referencias

Por último destacar que, como complemento a esta guía, el desarrollador siempre tendrá de referencia el código fuente de los plugins ya desarrollados: ../wiki/Plugins

# Guía de desarrollo de proyectos
La API-CNIG no obliga a utilizar ningún framework o librería para desarrollar proyectos, para su utilización se tendrá que importar los [CDN necesarios](https://github.com/IGN-CNIG/API-CNIG/wiki/Primeros-pasos) para su utilización. 

## Desarrollo de proyectos con React
Los visualizadores que realiza el CNIG con la API-CORE utilizan esta librería "[React](https://es.reactjs.org/)". Es una librería _open source_ para crear interfaces de usuarios. Para desarrollar con esta librería se tendrá que importar los CDN en el archivo index.html que se encuentra en la carpeta public. Con esto se podrá utilizar la API-CORE dentro de la carpeta src.

Para el desarrollo en local se utilizará el comando `npm start` o `npm run start`, este comando levanta un servidor de desarrollo.

Para compilar el proyecto se utilizará `npm run build`, en el caso de utilizar Maven se usará `mvn clean package`. 
