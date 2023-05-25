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
    color: '#6A0888'|| 'green', // Color del borde. Hexadecimal, nominal
    opacity: 0.5, // Opacidad del relleno
    // Patrón de relleno
    pattern: {
      name: 'square', // Nombre del patrón. // hatch(sombreado)|cross(cruz)|dot(punto)|circle(círculo)|square(cuadrado)|tile(mosaico)|		 
// woven(tejido)|crosses(cruces)|caps(tapas)|nylon(nylon)|hexagon(hexágono)|cemetry(cementerio)|sand(arena)|
// conglomerate(conglomerado)|gravel(grava)|brick(ladrillo)|dolomite(donomita)|coal(carbón)|breccia(brecha)|
// clay(arcilla)|flooded(inundado)|chaos(caos)|grass(hierba)|swamp(pantano)|wave(ola)| // vine(vid)|forest(bosque)|scrub(matorral)|tree(árbol)|pine(pino)|pines(pinos)|rock(rock)|rocks(rocks)|IMAGE(Imagen)
      scale: 1.3, // Escala del patrón
      // SOLO ICONO:
      // Si name = ICON
        size: 5, // Tamaño del patrón
        spacing: 80, // Separación del patrón     
        rotation: 20, // Rotación del patrón
        offset: 21,   
        color: color: '#FF0000' || 'red', // Color del patrón. Hexadecimal, nominal
        class: 'g-cartografia-save', 
      // si name = IMAGE
        src: 'http://url_imagen',
    }
  },
  //borde del polígono
  stroke: {
    color: '#C8FE2E' || 'green', // Color del borde. Hexadecimal, nominal
    width: 4, // Ancho de la línea
    linedash: [5,5,20], // Patrón de distancias
    linedashoffset: 1, // Offset de fase
    linecap: 'square', // Estilo de final de línea. round (borde redondeado)|square(borde cuadrado ligeramente alargado)|butt(borde cuadrado afilado)
    linejoin: 'miter', // Estilo de conexión de segmentos. miter(inglete)|round(redondo)|bevel(bisel)
    miterlimit: 15, // Tamaño máximo segmento de conexión
    opacity: 1,
    // Patrón de línea
    pattern: {
      name: 'breccia', // Nombre del patrón. hatch|cross|dot|circle
      // square|tile|woven|crosses|caps|nylon|hexagon|cemetry
      // sand|conglomerate|gravel|brick|dolomite|coal|breccia
      // clay|flooded|chaos|grass|swamp|wave|vine|forest|scrub
      // tree|pine|pines|rock|rocks|IMAGE
      size: 1, // Tamaño del patrón
      scale: 3, // Escalado del patrón
      // SOLO ICONO:
      // Si name = ICON
        color: '#FF0000', // Color del patrón
        rotation: 0, // Ángulo de rotación
        offset: 5, // Desplazamiento del patrón
        spacing: 2, // Espacio
        class: 'g-cartografia-save', 
      // Si name = Image
        src: 'http://url_imagen', // Url de la imagen para el patrón.
    }
  },
  //etiqueta del polígono
  label: {
    text: '{{distrito}}', // Texto etiqueta. fijo (texto fijo)|función(función JS que devuelve el valor)|atributo(atributo de la capa)
    font: 'bold 16px Courier New', // Fuente de la etiqueta
    scale: 0.9, // Escala de la etiqueta
    offset: [10, 0], // Desplazamiento en píxeles
    color: '#000', // Color del texto
    // Halo del texto
    stroke: {
      color: '#FF0000' || 'red', // Color de la fuente. Hexadecimal, nominal
      width: 5, // Grosor del halo
      linedash: [5,5,20], // Patrón de distancias
      linedashoffset: 1, // Offset de fase
      linecap: 'square', // Estilo de final de línea. round|square|butt
      linejoin: 'miter', // Estilo de conexión de segmentos. miter|round|bevel
      miterlimit: 15, // Tamaño máximo segmento de conexión
    },
    rotate: false, // Rotación con dispositivo
    rotation: 0.3, // Rotación de la etiqueta
    align: M.style.align.RIGHT, // Alineación horizontal. CENTER|LEFT|RIGHT
    baseline: M.style.baseline.TOP, // Altura de la etiqueta. TOP|BOTTOM|MIDDLE| 					         
    // ALPHABETIC|HANGING|IDEOGRAPHIC      
  }
});
```
> :bulb: Para las capas poligonales, el API aplica el estilo por defecto _M.style.Polygon.DEFAULT_. Para cambiarlo, basta con redefinir dicha constante.  

> Otros M.style.pattern: HATCH | CROSS | DOT | CIRCLE | SQUARE | TILE | WOVEN | CROSSES | CAPS | NYLON | HEXAGON | CEMETRY | SAND | CONGLOMERATE | GRAVEL | BRICK | DOLOMITE | COAL | BRECCIA | CLAY | FLOODED | CHAOS | GRASS | SWAMP | WAVE | VINE | FOREST | SCRUB | TREE | PINE | PINES | ROCK | ROCKS | CHARACTER | ICON | IMAGE