![mind_map_line_v1](https://user-images.githubusercontent.com/50570110/212869654-74c8bcc1-075b-480a-8da7-7a923f03983b.jpg)
Al igual que con el resto de simbología básica, la simbología lineal que deseemos crear es la que establece qué parámetros usar, de entre todos los disponibles. Así por ejemplo, serían válidos todos los siguientes estilos:  
```javascript  
// linea amarilla de grosor dos
let estilo1 = new M.style.Line({
    fill: {
       color: 'yellow',
       width: 2
    }
});

// linea roja semitransparente con borde negro y etiqueta
let estilo2 = new M.style.Line({
    fill: {
       color: 'red',
       width: 3,
       opacity: 0.5,
    },
    // borde exterior de la linea
    'stroke': {
       color: '#000000',
       width: 5,
    },
    // etiquetado de la linea
    'label': {
       // texto o funcion de etiquetado
       text: function(feature) {
        return feature.getAttribute('nombre');
       },
       font: 'bold italic 10px Comic Sans MS',
     }
});
```
A continuación se describen todos los parámetros posibles, siempre teniendo en cuenta que solo son necesarios los que se requieran para cada estilo:
```javascript
let line = new M.style.Line({
  // Relleno de la línea
  fill: {
    color: '#F54700'||'yellow', // Color de relleno. Hexadecimal, nominal
    width: 3, // Grosor de la linea 
    opacity: 0.5, // Transparencia. 0(transparente)|1(opaca)
    // Patrones para la línea
    pattern: {
      name: 'hatch', // Nombre del patrón. hatch(sombreado)|cross(cruz)|dot(punto)|circle(círculo)|square(cuadrado)|tile(mosaico)		 
      // woven(tejido)|crosses(cruces)|caps(tapas)|nylon(nylon)|hexagon(hexágono)|cemetry(cementerio)|sand(arena)|conglomerate(conglomerado)|gravel(grava)
      // brick(ladrillo)|dolomite(donomita)|coal(carbón)|breccia(brecha)|clay(arcilla)|flooded(inundado)|chaos(caos)|grass(hierba)|swamp(pantano)|wave(ola)
      // vine(vid)|forest(bosque)|scrub(matorral)|tree(árbol)|pine(pino)|pines(pinos)|rock(rock)|rocks(rocks)|Image(Imagen)
      size: 1, // Tamaño del patrón
      scale: 3, // Escalado del patrón
      // SOLO ICONO:
      // Si name = ICON
      color: '#FF0000' || 'red', // Color del patrón.Hexadecimal, nominal
      rotation: 0, // Ángulo de rotación
      offset: 5, // Desplazamiento del patrón
      spacing: 2, // Espacio
      class: 'g-cartografia-save', 
      // Si name = Image
      src: 'http://url_imagen', // Url de la imagen para el patrón.
    }
  },
  // borde exterior de la línea
  stroke: {
    color: 'red'||'#C8FE2E', // Color del borde exterior. Hexadecimal, nominal
    width: 5, // Grosor del borde, superior al de fill para su correcta visualización ya que si no quedaría por debajo del relleno
    linedash: [5,5,20], // Patrón de distancias
    linedashoffset: 1, // Offset de fase
    linecap: 'square', // Estilo de final de línea. round (borde redondeado)|square(borde cuadrado ligeramente alargado)|butt(borde cuadrado afilado)
    linejoin: 'miter', // Estilo de conexión de segmentos. miter(inglete)|round(redondo)|bevel(bisel)
    miterlimit: 15, // Tamaño máximo segmento de conexión
    opacity: 1,
  },
  // etiquetado de la línea
  label: {
    text: function(feature) { // Texto o función de etiquetado
      return feature.getAttribute('nombre');
    },                                
    font: 'bold 10px Comic Sans MS', // Fuente de etiquetado
    scale: 0.9, // Escalado a aplicar
    offset: [10, 20], // Desplazamiento de etiquetado en píxeles
    color: 'red'||'#2EFEC8', // Color de la etiqueta. Hexadecimal, nominal
    // Halo de la etiqueta
    stroke: {
      color: '#C8FE2E', // Color del halo. Hexadecimal, nominal
      width: 3, // Grosor del halo
      linedash: [5,5,20], // Patrón de distancias
      linedashoffset: 1, // Offset de fase
      linecap: 'square', // Estilo de final de línea. round (borde redondeado)|square(borde cuadrado ligeramente alargado)|butt(borde cuadrado afilado)
      linejoin: 'miter', // Estilo de conexión de segmentos. miter(inglete)|round(redondo)|bevel(bisel)
      miterlimit: 15, // Tamaño máximo segmento de conexión   
    },
    rotate: false, // Rotación con dispositivo
    rotation: 0.5, // Ángulo de rotación
    align: M.style.align.LEFT, // Alineación. RIGHT|LEFT|CENTER
    baseline: M.style.baseline.TOP, // Altura de la etiqueta. TOP|BOTTOM|MIDDLE| 					         
    // ALPHABETIC | HANGING | IDEOGRAPHIC
    smooth: true,
    textoverflow: 'hidden', // Desbordamiento de texto ellipsis|hidden|visible
    minwidth: 60, // Propiedad que define el ancho minimo de un elemento
    path: true, // Seguimiento de la geometría. IMPORTANTE: puede afectar seriamente al rendimiento si está activado
  } 
});
```
> :bulb: Para las capas lineales, el API aplica el estilo por defecto _M.style.Line.DEFAULT_. Para cambiarlo, basta con redefinir dicha constante y asignarle el estilo deseado.  