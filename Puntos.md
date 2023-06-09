![mind_map_point](https://user-images.githubusercontent.com/50570110/212845420-6183de2d-08ce-43c3-b5f8-09fe8ae6f008.jpg)

La simbología que deseemos crear es la que establece qué parámetros son necesarios, sin que existan parámetros intrínsecamente obligatorios. Así por ejemplo, serían válidos todos los siguientes estilos:  
```javascript  
// Punto con relleno rojo
let estilo1 = new M.style.Point({
   fill: {  
     color: 'red',
   }
});

// Punto de tamaño 5 con relleno verde semitransparente y borde rojo
let estilo2 = new M.style.Point({
   radius: 5, 
   fill: {  
     color: 'green',
     opacity: 0.5
   },
   stroke: {
     color: '#FF0000'
   }
});

// Punto con icono y etiqueta con su nombre
let estilo3 = new M.style.Point({
  icon: {
    src: 'http://URL_ICONO/icono.png'
  },
  label: {
    text: '{{nombre}}'
  }
});

// Asignamos uno de los estilos a la capa
capaVector.setStyle(estilo1);

```
A continuación se describen todos los parámetros posibles, siempre teniendo en cuenta lo anteriormente comentado respecto a la obligatoriedad de los mismos:

```javascript  
M.style.Point({
  radius: 8, // Radio del punto. Numérico
  // Relleno
  fill: {
    color: '#F54700' || 'red', // Color de relleno. Hexadecimal, nominal
    opacity: 0.5, // Transparencia. 0(transparente)|1(opaco)
  },
  // Borde exterior
  stroke: {
    color: '#C8FE2E' || 'green', // Color del borde. Hexadecimal, nominal
    width: 2, // Grosor en pixeles
    linedash: [5, 5, 20], // Patrón de distancias
    linedashoffset: 1, // Offset de fase
    linecap: 'square', // Estilo de final de línea. round (borde redondeado)|square(borde cuadrado ligeramente alargado)|butt(borde cuadrado afilado)
    linejoin: 'miter', // Estilo de conexión de segmentos. miter(inglete)|round(redondo)|bevel(bisel)
    miterlimit: 15, // Tamaño máximo segmento de conexión
    opacity: 1,
  },
  // Etiquetado
  label: {
    text: 'Etiqueta', // Texto a escribir
    font: 'bold 19px Comic Sans MS', // Fuente y características
    color: '#FF0000' || 'red', // Color de la fuente. Hexadecimal, nominal
    rotate: false, // Debe o no rotar con la pantalla
    scale: 0.9, // Factor de escala de la fuente
    offset: [10, 20],
    // Halo de la fuente
    stroke: {
      color: 'yellow' || '#FFF000', // Color de relleno del halo. Hexadecimal, nominal
      width: 2, // Grosor en píxeles del halo
      linedash: [5, 5, 20], // Patrón de distancias de la línea
      linedashoffset: 1, // Offset de fase
      linecap: 'square', // Estilo de final de línea. round (borde redondeado)|square(borde cuadrado ligeramente alargado)|butt(borde cuadrado afilado)
      linejoin: 'miter', // Estilo de conexión de segmentos. miter(inglete)|round(redondo)|bevel(bisel)
      miterlimit: 15, // Tamaño máximo segmento de conexión
    },
    rotation: 0.5, // Rotación de la etiqueta
    align: M.style.align.RIGHT, // Alineación. RIGHT|LEFT|CENTER
    baseline: M.style.baseline.TOP, // Altura de la etiqueta. TOP|BOTTOM|MIDDLE|
    // ALPHABETIC|HANGING|IDEOGRAPHIC
  },
  // Icono tipo imagen
  icon: {
    src: 'http://url_imagen', // Url de la imagen
    rotation: 0.5, // Rotación de la imagen
    scale: 0.5, // Factor de escala
    opacity: 0.8, // Transparencia del icono. 0(transparente)|1(opaco)
    anchor: [0.5, 1.9], // Desplazamiento respecto al punto
    anchororigin: 'top-left', // Ubicación inicial de la coordenada respecto al icono
    anchorxunits: 'fraction', // Unidades de desplazamiento de anchor. fraction | pixel
    anchoryunits: 'fraction',
    rotate: false, // Rotación con dispositivo
    // Offset permite recortar la imagen
    offsetorigin: 'top-left', // Punto de referencia para el corte. bottom-left/right|top-left/right
    offset: [10, 0], // Píxeles a mover el punto de referencia en cada eje
    size: [5, 15], // Píxeles a recortar desde el offset en cada eje
    crossorigin: null, // null||'Anonymous'(permite la descarga no autenticada de la imagen de origen cruzado)
    snaptopixel: true, // Renderizado. true(nítido)|false(desenfoque)
    // Relleno del SVG
    fill: {
      color: '#FF0000' || 'red', // Color de relleno. Hexadecimal, nominal
      opacity: 0.5, // Transparencia. 0(transparente)|1(opaco)
    },
    // Halo del SVG
    stroke: {
      color: '#006CFF' || 'blue', // Hexadecimal, nominal
      width: 1,
    },
  },
  // Icono tipo FontSymbol
  icon: {
    form: M.style.form.LOZENGE, // Forma del fontsymbol.
    // BAN(cículo)|BLAZON(diálogo cuadrado)|BUBBLE(diálogo redondo)|CIRCLE(círculo)|LOZENGE(diamante)|MARKER(diálogo redondeado)
    // NONE(ninguno)|SHIELD(escudo)|SIGN(triángulo)|SQUARE(cuadrado)|TRIANGLE(triángulo invertido)
    class: 'g-cartografia-alerta',
    fontsize: 0.5,
    radius: 8, // Tamaño
    rotation: 0, // Giro del icono en radianes
    rotate: false, // Activar rotación con dispositivo
    offset: [0, 0], // Desplazamiento en píxeles en los ejes x,y
    color: '006CFF' || 'blue', // Hexadecimal, nominal
    fill: '#8A0829' || 'red', // Color de relleno. Hexadecimal, nominal
    gradientcolor: '#088A85' || 'blue', // Color del borde. Hexadecimal, nominal
    gradient: true, // Degradado entre color de borde e interior
    opacity: 0.5, // Transparencia. 0(transparente)|1(opaco)
  },
});
``` 
> :bulb: Para las capas puntuales, el API aplica el estilo por defecto _M.style.Point.DEFAULT_. Para cambiarlo, basta con redefinir dicha constante.  
### Ejemplos
**Estilo aleatorio a capa vectorial WFS**: https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/estiloAleatorio01.html