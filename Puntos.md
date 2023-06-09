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
  // Radio del punto. Numérico
  radius: 8,
  // Relleno
  fill: {
    // Color de relleno. Hexadecimal, nominal
    color: '#F54700' || 'red',
    // Transparencia. 0(transparente)|1(opaco)
    opacity: 0.5,
  },
  // Borde exterior
  stroke: {
    // Color del borde. Hexadecimal, nominal
    color: '#C8FE2E' || 'green',
    // Grosor en pixeles
    width: 2,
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
  // Etiquetado
  label: {
    // Texto a escribir
    text: 'Etiqueta',
    // Fuente y características
    font: 'bold 19px Comic Sans MS',
    // Color de la fuente. Hexadecimal, nominal
    color: '#FF0000' || 'red',
    // Debe o no rotar con la pantalla
    rotate: false,
    // Factor de escala de la fuente
    scale: 0.9,
    // Desplazamiento en pixeles
    offset: [10, 20],
    // Halo de la fuente
    stroke: {
      // Color de relleno del halo. Hexadecimal, nominal
      color: 'yellow' || '#FFF000',
      // Grosor en píxeles del halo
      width: 2,
      // Patrón de distancias de la línea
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
    // Rotación de la etiqueta
    rotation: 0.5,
    // Alineación. RIGHT|LEFT|CENTER
    align: M.style.align.RIGHT,
    // Altura de la etiqueta. TOP|BOTTOM|MIDDLE|
    // ALPHABETIC|HANGING|IDEOGRAPHIC
    baseline: M.style.baseline.TOP,
  },
  // Icono tipo imagen
  icon: {
    // Url de la imagen
    src: 'http://url_imagen',
    // Rotación de la imagen
    rotation: 0.5,
    // Factor de escala
    scale: 0.5,
    // Transparencia del icono. 0(transparente)|1(opaco)
    opacity: 0.8,
    // Desplazamiento respecto al punto
    anchor: [0.5, 1.9],
    // Ubicación inicial de la coordenada respecto al icono
    anchororigin: 'top-left',
    // Unidades de desplazamiento de anchor. fraction | pixel
    anchorxunits: 'fraction',
    anchoryunits: 'fraction',
    // Rotación con dispositivo
    rotate: false,
    // Offset permite recortar la imagen
    // Punto de referencia para el corte. bottom-left/right|top-left/right
    offsetorigin: 'top-left',
    // Píxeles a mover el punto de referencia en cada eje
    offset: [10, 0],
    // Píxeles a recortar desde el offset en cada eje
    size: [5, 15],
    // null||'Anonymous'(permite la descarga no autenticada de la imagen de origen cruzado)
    crossorigin: null,
    // Renderizado. true(nítido)|false(desenfoque)
    snaptopixel: true,
    // Relleno del SVG
    fill: {
      // Color de relleno. Hexadecimal, nominal
      color: '#FF0000' || 'red',
      // Transparencia. 0(transparente)|1(opaco)
      opacity: 0.5,
    },
    // Halo del SVG
    stroke: {
      // Hexadecimal, nominal
      color: '#006CFF' || 'blue',
      // Tamaño
      width: 1,
    },
  },
  // Icono tipo FontSymbol
  icon: {
    // Forma del fontsymbol.
    // BAN(cículo)|BLAZON(diálogo cuadrado)|BUBBLE(diálogo redondo)|CIRCLE(círculo)|LOZENGE(diamante)|MARKER(diálogo redondeado)
    // NONE(ninguno)|SHIELD(escudo)|SIGN(triángulo)|SQUARE(cuadrado)|TRIANGLE(triángulo invertido)
    form: M.style.form.LOZENGE,
    // Clase fuente
    class: 'g-cartografia-alerta',
    // Tamaño de la fuente
    fontsize: 0.5,
    // Tamaño
    radius: 8,
    // Giro del icono en radianes
    rotation: 0,
    // Activar rotación con dispositivo
    rotate: false,
    // Desplazamiento en píxeles en los ejes x,y
    offset: [0, 0],
    // Hexadecimal, nominal
    color: '006CFF' || 'blue',
    // Color de relleno. Hexadecimal, nominal
    fill: '#8A0829' || 'red',
    // Color del borde. Hexadecimal, nominal
    gradientcolor: '#088A85' || 'blue',
    // Degradado entre color de borde e interior
    gradient: true,
    // Transparencia. 0(transparente)|1(opaco)
    opacity: 0.5,
  },
});
``` 
> :bulb: Para las capas puntuales, el API aplica el estilo por defecto _M.style.Point.DEFAULT_. Para cambiarlo, basta con redefinir dicha constante.  

**Ejemplo funcional**
* [Estilo aleatorio a capa vectorial WFS](https://componentes.cnig.es/GaleriaEjemplos_APICNIG/ejemplos/estiloAleatorio01.html)
