Existe la posibilidad de crear controles personalizados en un mapa. Para guiar al desarrollador, se va a explicar un ejemplo de uso donde haciendo click sobre el mapa, aparecerá una alerta de html.

Para llegar a ello, se siguen los siguientes pasos:

1./ Creamos un objeto "control", a partir de la implementación de la clase control y dándole un nombre al nuevo control. Este objeto control nos servirá de plantilla para darle una funcionalidad :

```JS
    // 1. Se crea un control, primer parámetro la implementación del control, segundo parámetro el nombre del control
    const control = new M.Control(new M.impl.Control(), 'ControlPrueba');
```

2./ Se sobrescribe el método createview, que es el que tiene la lógica del control. Tiene la peculiaridad que tiene que devolver un objeto html, en este ejemplo devolveremos un div vacío, pero cuando un control se integra en un panel, el contenido del panel se añade a partir de este html del control.

```JS
    // 2. Se sobrescribe el método, tiene que devolver un elemento HTML
    control.createView = (map) => {
      const contenedor = document.createElement('div');
      map.on('click', (evt) => {
        console.log(map.getControls())
        alert('Nombre del control: '+map.getControls()[0].name)
      });
      return contenedor;
    }
```

3./ Por último se añade el control al mapa

```JS
    // 3. Se añade el control al panel
    const mapajs = M.map({
      container: 'mapjs',
    });
    mapajs.addControls(control);
```

Para crear un control que se pueda activar/desactivar desde un botón en el mapa, habrá que crear un panel primero y añadir este panel al mapa.

## Ayuda del plugin
Es recomendable crear una ayuda para poder explicar como se comporta el control, se podrá utilizar el plugin de ayuda ([Help](https://github.com/IGN-CNIG/API-CNIG/blob/develop/api-ign-js/src/plugins/help/README.md)) para poder mostrar la ayuda en el visualizador.

Pasos para crear la ayuda desde cliente:

1./ Crear un "String" que tendrá el contenido de la ayuda.  
Estructura del HTML:
```javascript
const myhelp = `
<div>
   <!--Título-->
   <h2 style="text-align: center; color: #fff; background-color: #364b5f; padding: 8px 10px;">Título del Control <img style="vertical-align: bottom; filter: invert(100%);" src="../facade/assets/images/icon.svg" width="30" height="30"></h2>
    <!--Contenido-->
   <div>
      <p>{{translations.help1}}</p>
   </div>
</div>
`
```
2./ Crear una función getHelp donde devolverá un objeto con el título y el contenido del control. Se tiene que tener en cuenta las traducciones (archivos es.json y en.json).
```javascript
  control.getHelp = () => {
    return {
      title: this.name, // Nombre del control
      content: new Promise((success) => {
        const html = M.template.compileSync(myhelp, {
          vars: {
            urlImages: `${M.config.MAPEA_URL}plugins/nombrePlugin/images/`, // Img del control
            translations: {
              help1: getValue('textHelp.help1'),
            },
          },
        });
        success(html);
      }),
    };
  }

```
