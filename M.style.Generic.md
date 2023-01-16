Permite definir las características de todos los atributos de la simbología, para cada tipo de geometría que queramos que aplique en nuestra capa: 

```javascript
let estilo1 = new M.style.Generic({
   point: {
     // Definición atributos para puntos
   },
   polygon: {
    // Definición atributos para polígonos
   },
   line: {
    // Definición atributos para lineas
   }
});
```
Solo son necesarias las definiciones que apliquen a la capa. Es decir, si la capa contiene únicamente elementos de tipo punto, bastaría con incluir la definición 'point'. Si la capa contiene elementos de tipo punto y poligonal, bastaría con incluir las definiciones 'point' y 'polygon'. El estilo definido para un tipo de geometría que no exista en la capa se ignora. 

A continuación se describen los parámetros de cada tipo de geometría:  
&nbsp;&nbsp;&nbsp;&#8226; [Point](M.style.Generic#point)  
&nbsp;&nbsp;&nbsp;&#8226; Line  
&nbsp;&nbsp;&nbsp;&#8226; Polygon  

## Point
La simbología que deseemos crear es la que establece qué parámetros son necesarios, sin que existan parámetros intrínsecamente obligatorios. Así por ejemplo, serían válidos todos los siguientes estilos: 
```javascript
// Punto con relleno rojo
let estilo1 = new M.style.Generic({
  point: {
   fill: {  
     color: 'red',
   }
 }
});

// Punto de tamaño 5 con relleno verde semitransparente y borde rojo
let estilo2 = new M.style.Generic({
  point: {
   radius: 5, 
   fill: {  
     color: 'green',
     opacity: 0.5
   },
   stroke: {
     color: '#FF0000'
   }
 }
});

// Punto con icono y etiqueta con su nombre
let estilo3 = new M.style.Generic({
 point: {
  icon: {
    src: 'http://URL_ICONO/icono.png'
  },
  label: {
    text: '{{nombre}}'
  }
 }
});
```
A continuación se describen todos los parámetros posibles, siempre teniendo en cuenta lo anteriormente comentado respecto a la obligatoriedad de los mismos: 
```javascript
M.style.Generic({
 point: {
   radius: 8, // Radio del punto. Numérico
   // Relleno 
   fill: {  
     color: 'red',  // Color de relleno. Hexadecimal, nominal 
     opacity: 0.5   // Transparencia. 0 (transparente) | 1 (opaco)
   },
   // Borde exterior
   stroke: {
     color: '#C8FE2E',   // Color del borde. Hexadecimal, nominal
     width: 2,           // Grosor en pixeles
     linedash: [5,5,20], // Patrón de distancias
     linedashoffset: 1,  // Offset de fase
     linecap: 'square',  // Estilo de final de linea. round | square | butt
     linejoin: 'miter',  // Estilo de conexión de segmentos. miter | round | bevel
     miterlimit: 15      // Tamaño máximo segmento de conexión
   },
   // Etiquetado
   label: {
     text: 'Etiqueta',                // Texto a escribir
     font: 'bold 19px Comic Sans MS', // Fuente y características
     color: '#FF0000',                // Color de la fuente
     rotate: false,                   // Debe o no rotar con la pantalla
     scale: 0.9,                      // Factor de escala de la fuente
     offset: [10, 20],
     // Halo de la fuente
     stroke: {
       color: 'yellow',     // Color de relleno del halo
       width: 2,            // Grosor en píxeles del halo
       linedash: [5,5,20],  // Patrón de distancias de la linea
       linedashoffset: 1,   // Offset de fase
       linecap: 'square',   // Estilo de final de linea. round | square | butt
       linejoin: 'miter',   // Estilo de conexión de segmentos. miter | round | bevel
       miterlimit: 15       // Tamaño máximo segmento de conexión
     },
     rotation: 0.5,                  // Rotación de la etiqueta 
     align: M.style.align.RIGHT,     // Alineación. RIGHT | LEFT | CENTER
     baseline: M.style.baseline.TOP  // Altura de la etiqueta. TOP | BOTTOM | MIDDLE | 					          // ALPHABETIC | HANGING | IDEOGRAPHIC
   },
  // Icono tipo imagen
  icon: {
    src: 'http://url_imagen',  // Url de la imagen
    rotation: 0.5,             // Rotación de la imagen
    scale: 0.5,                // Factor de escala
    opacity: 0.8,              // Transparencia del icono. 0 (transparente) | 1 (opaco)
    anchor: [0.5, 1.9],        // Desplazamiento respecto al punto
    anchororigin: 'top-left',  // Ubicación inicial de la coordenada respecto al icono
    anchorxunits: 'fraction',  // Unidades de desplazamiento de anchor. fraction | pixel
    anchoryunits: 'fraction',
    rotate: false,             // Rotación con dispositivo
    // Offset permite recortar la imagen
    offsetorigin: 'top-left',  // Punto de referencia para el corte. bottom-left/right | top-left/right
    offset: [10, 0],           // Píxeles a mover el punto de referencia en cada eje
    size: [5, 15],              // Píxeles a recortar desde el offset en cada eje
    crossorigin: null,
    snaptopixel: true,         // Renderizado. true (nítido) | false (desenfoque)
    // Relleno del SVG
    fill: {
      color: 'red',  // Color de relleno. Hexadecimal, nominal 
      opacity: 0.5   // Transparencia. 0 (transparente) | 1 (opaco)
   },
   // Halo del SVG
   stroke: {
      color: 'blue',
      width: 1
   }
  },
  // Icono tipo FontSymbol
  icon: {
    form: M.style.form.LOZENGE,    // Forma del fontsymbol.
    					// BAN | BLAZON | BUBBLE | CIRCLE | LOZENGE | 						// MARKER | NONE | SHIELD | SIGN |  SQUARE |
    					//  TRIANGLE
    class: "g-cartografia-alerta",
    fontsize: 0.5,
    radius: 8,                    // Tamaño
    rotation: 0,                  // Giro del icono en radianes
    rotate: false,                // Activar rotación con dispositivo
    offset: [0, 0],               // Desplazamiento en píxeles en los ejes x,y
    color: 'blue',
    fill: '#8A0829',              // Color de relleno
    gradientcolor: '#088A85',     // Color del borde
    gradient: true,               // Degradado entre color de borde e interior
    opacity: 0.5                  // Transparencia. 0 (transparente) | 1 (opaco)
   }
  }
 });
```


