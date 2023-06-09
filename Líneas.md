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
    // Color de relleno. Hexadecimal, nominal
    color: '#F54700' || 'yellow',
    // Grosor de la linea 
    width: 3,
    // Transparencia. 0(transparente)|1(opaca)
    opacity: 0.5,
    // Patrones para la línea
    pattern: {
      // Nombre del patrón. hatch(sombreado)|cross(cruz)|dot(punto)|circle(círculo)|square(cuadrado)|tile(mosaico)		 
      // woven(tejido)|crosses(cruces)|caps(tapas)|nylon(nylon)|hexagon(hexágono)|cemetry(cementerio)|sand(arena)|conglomerate(conglomerado)|gravel(grava)
      // brick(ladrillo)|dolomite(donomita)|coal(carbón)|breccia(brecha)|clay(arcilla)|flooded(inundado)|chaos(caos)|grass(hierba)|swamp(pantano)|wave(ola)
      // vine(vid)|forest(bosque)|scrub(matorral)|tree(árbol)|pine(pino)|pines(pinos)|rock(rock)|rocks(rocks)|Image(Imagen)
      name: 'hatch',
      // Tamaño del patrón
      size: 1,
      // Escalado del patrón
      scale: 3,
      // SOLO ICONO:
      // Si name tiene valor 'ICON'
      // Color del patrón.Hexadecimal, nominal
      color: '#FF0000' || 'red',
      // Ángulo de rotación
      rotation: 0,
      // Desplazamiento del patrón
      offset: 5,
      // Espacio
      spacing: 2,
      // Clase fuente
      class: 'g-cartografia-save',
      // Si name tiene valor Image
      // Url de la imagen para el patrón.
      src: 'http://url_imagen',
    }
  },
  // borde exterior de la línea
  stroke: {
    // Color del borde exterior. Hexadecimal, nominal
    color: 'red' || '#C8FE2E',
    // Grosor del borde, superior al de fill para su correcta visualización ya que si no quedaría por debajo del relleno
    width: 5,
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
  },
  // etiquetado de la línea
  label: {
    // Texto o función de etiquetado
    text: function(feature) {
      return feature.getAttribute('nombre');
    },
    // Fuente de etiquetado
    font: 'bold 10px Comic Sans MS',
    // Escalado a aplicar
    scale: 0.9,
    // Desplazamiento de etiquetado en píxeles
    offset: [10, 20],
    // Color de la etiqueta. Hexadecimal, nominal
    color: 'red' || '#2EFEC8',
    // Halo de la etiqueta
    stroke: {
      // Color del halo. Hexadecimal, nominal
      color: '#C8FE2E',
      // Grosor del halo
      width: 3,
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
    },
    // Rotación con dispositivo
    rotate: false,
    // Ángulo de rotación
    rotation: 0.5,
    // Alineación. RIGHT|LEFT|CENTER
    align: M.style.align.LEFT,
    // Altura de la etiqueta. TOP|BOTTOM|MIDDLE| 					         
    // ALPHABETIC | HANGING | IDEOGRAPHIC
    baseline: M.style.baseline.TOP,
    // Efecto listo
    smooth: true,
    // Desbordamiento de texto ellipsis|hidden|visible
    textoverflow: 'hidden',
    // Propiedad que define el ancho minimo de un elemento
    minwidth: 60,
    // Seguimiento de la geometría. IMPORTANTE: puede afectar seriamente al rendimiento si está activado
    path: true,
  }
});
```
> :bulb: Para las capas lineales, el API aplica el estilo por defecto _M.style.Line.DEFAULT_. Para cambiarlo, basta con redefinir dicha constante y asignarle el estilo deseado.  