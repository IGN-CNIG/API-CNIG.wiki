Algunos plugins tienen un ciclo de uso simple: 
* Se activan, el usuario interactúa con el mapa, y se desactivan. 
* O puede incluso que estén siempre activos y no tengan botón asociado para activarlos/desactivarlos. 

Sin embargo, es común que el plugin necesite una interfaz para que el usuario interactúe con ella, o en la que deba mostrar información. Esa interfaz se define en la plantilla o template. 

```html
<div class="m-miplugin">
   <button id="m-miplugincontrol-button">Show message</button>
</div>
```  
La interfaz es por tanto código html tan simple o complejo como requiera, y puede ser construida con [Handlebars](http://handlebarsjs.com/). Las plantillas de Handlebars parecen texto normal con expresiones Handlebars incrustadas que al ejecutar la plantilla se reemplazan con valores de un objeto de entrada. 

* Los estilos pueden definirse en el fichero [miplugin.css](../wiki/Fichero-css).  
* En la sección [Gestión de parámetros](../wiki/Gestión-de-parámetros) de esta wiki se explica cómo pueden utilizarse en el template parámetros establecidos por el plugin.
* El plugin se encarga de la lógica asociada a esta vista, incluida la [gestión de eventos](../wiki/Gestión-de-eventos).  