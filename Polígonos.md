![mind_map_polygon_v1](https://user-images.githubusercontent.com/50570110/212857593-a35576a1-17ce-4520-8879-eb4282cadfc9.jpg)
Un estilo poligonal puede ser tan simple o complejo como queramos. En base a la simbología que queramos definir, habrá que usar unos u otros parámetros de entre todos los existentes. Ejemplos:  

```javascript  
// Polígono verde
let estilo1 = new M.style.Polygon({
   fill: {
     color: 'green'
   }
});

// Polígono rosa semitransparente con borde rojo de grosor dos
let estilo2 = new M.style.Polygon({
   fill: {
     color: 'pink',
     opacity: 0.5,
   },
   stroke: {
     color: '#FF0000',
     width: 2
   }
});
```
A continuación se presenta una lista de todos los parámetros posibles:
```javascript
let stylePol = new M.style.Polygon({
  //Relleno del polígono
  fill: {
    // Color del borde. Hexadecimal, nominal
    color: '#6A0888' || 'green',
    // Opacidad del relleno
    opacity: 0.5,
    // Patrón de relleno
    pattern: {
      // Nombre del patrón. // hatch(sombreado)|cross(cruz)|dot(punto)|circle(círculo)|square(cuadrado)|tile(mosaico)|		 
      // woven(tejido)|crosses(cruces)|caps(tapas)|nylon(nylon)|hexagon(hexágono)|cemetry(cementerio)|sand(arena)|
      // conglomerate(conglomerado)|gravel(grava)|brick(ladrillo)|dolomite(donomita)|coal(carbón)|breccia(brecha)|
      // clay(arcilla)|flooded(inundado)|chaos(caos)|grass(hierba)|swamp(pantano)|wave(ola)| // vine(vid)|forest(bosque)|scrub(matorral)|tree(árbol)|pine(pino)|pines(pinos)|rock(rock)|rocks(rocks)|IMAGE(Imagen)
      name: 'square',
      // Escala del patrón
      scale: 1.3,
      // SOLO ICONO:
      // Si name tiene valor ICON
      // Tamaño del patrón
      size: 5,
      // Separación del patrón     
      spacing: 80,
      // Rotación del patrón
      rotation: 20,
      // Desplazamiento en pixeles
      offset: 21,
      // Color del patrón. Hexadecimal, nominal
      color: '#FF0000' || 'red',
      // Clase fuente
      class: 'g-cartografia-save',
      // si name tiene valor IMAGE
      src: 'http://url_imagen',
    }
  },
  // borde del polígono
  stroke: {
    // Color del borde. Hexadecimal, nominal
    color: '#C8FE2E' || 'green',
    // Ancho de la línea
    width: 4,
    // Patrón de distancias
    linedash: [5, 5, 20],
    // Offset de fase
    linedashoffset: 1,
    // Estilo de final de línea. round (borde redondeado)|square(borde cuadrado ligeramente alargado)|butt(borde cuadrado afilado)
    linecap: 'square',
    // Estilo de conexión de segmentos. miter(inglete)|round(redondo)|bevel(bisel)
    linejoin: 'miter',
    // Tamaño máximo segmento de conexión
    miterlimit: 15,
    // Opacidad
    opacity: 1,
    // Patrón de línea
    pattern: {
      // Nombre del patrón. hatch|cross|dot|circle
      // square|tile|woven|crosses|caps|nylon|hexagon|cemetry
      // sand|conglomerate|gravel|brick|dolomite|coal|breccia
      // clay|flooded|chaos|grass|swamp|wave|vine|forest|scrub
      // tree|pine|pines|rock|rocks|IMAGE
      name: 'breccia',
      // Tamaño del patrón
      size: 1,
      // Escalado del patrón
      scale: 3,
      // SOLO ICONO:
      // Si name tiene valor 'ICON'
      // Color del patrón
      color: '#FF0000',
      // Ángulo de rotación
      rotation: 0,
      // Desplazamiento del patrón
      offset: 5,
      // Espacio
      spacing: 2,
      // Clase de la fuente
      class: 'g-cartografia-save',
      // Si name tiene valor 'Image'
      // Url de la imagen para el patrón.
      src: 'http://url_imagen',
    }
  },
  //etiqueta del polígono
  label: {
    // Texto etiqueta. fijo (texto fijo)|función(función JS que devuelve el valor)|atributo(atributo de la capa)
    text: '{{distrito}}',
    // Fuente de la etiqueta
    font: 'bold 16px Courier New',
    // Escala de la etiqueta
    scale: 0.9,
    // Desplazamiento en píxeles
    offset: [10, 0],
    // Color del texto
    color: '#000',
    // Halo del texto
    stroke: {
      // Color de la fuente. Hexadecimal, nominal
      color: '#FF0000' || 'red',
      // Grosor del halo
      width: 5,
      // Patrón de distancias
      linedash: [5, 5, 20],
      // Offset de fase
      linedashoffset: 1,
      // Estilo de final de línea. round|square|butt
      linecap: 'square',
      // Estilo de conexión de segmentos. miter|round|bevel
      linejoin: 'miter',
      // Tamaño máximo segmento de conexión
      miterlimit: 15,
    },
    // Rotación con dispositivo
    rotate: false,
    // Rotación de la etiqueta
    rotation: 0.3,
    // Alineación horizontal. CENTER|LEFT|RIGHT
    align: M.style.align.RIGHT,
    // Altura de la etiqueta. TOP|BOTTOM|MIDDLE| 					         
    // ALPHABETIC|HANGING|IDEOGRAPHIC 
    baseline: M.style.baseline.TOP,
  }
});

```
> :bulb: Para las capas poligonales, el API aplica el estilo por defecto _M.style.Polygon.DEFAULT_. Para cambiarlo, basta con redefinir dicha constante.  

> Otros M.style.pattern: HATCH | CROSS | DOT | CIRCLE | SQUARE | TILE | WOVEN | CROSSES | CAPS | NYLON | HEXAGON | CEMETRY | SAND | CONGLOMERATE | GRAVEL | BRICK | DOLOMITE | COAL | BRECCIA | CLAY | FLOODED | CHAOS | GRASS | SWAMP | WAVE | VINE | FOREST | SCRUB | TREE | PINE | PINES | ROCK | ROCKS | CHARACTER | ICON | IMAGE