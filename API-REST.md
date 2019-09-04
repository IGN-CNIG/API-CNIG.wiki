El API prové de un servicio rest que, mediante una url, permite construir un visualizador sin conocimientos previos. El visualizador puede ser incrustada en cualquier web mediante un iframe.

Por tanto, mediante parámetros en la url, podremos configurar un mapa, los parámetros posibles a configurar son: 


<table>
             <tbody>
          <tr>
            <th scope="col"><b>Parámetro</b></th>
            <th colspan="2" scope="col"><b>Descripción</b></th>
          </tr>
<tr>
            <td rowspan="7"><b>layers</b></td>
            <td colspan="2">indica el/las capas a cargar</td>
          </tr>
          <tr>
            <td>Parámetros WMS</td>
            <td>- <u>tipoCapa</u>: WMS<br>- <u>nombreLeyenda</u>: nombre que aparecerá en la leyenda<br>- 
 <u>urlServicio</u>: url al servicio OGC<br>- 
 <u>nombreCapa</u>: nombre de la capa OGC<br>- 
 <u>transparent</u>: 'false' si es una capa base, 'true' en caso contrario<br>- 
 <u>tiled</u>: 'true' si queremos dividir la capa en tiles, 'false' en caso contrario </td>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='INCORPORAR URL'>INCORPORAR URL</a></td>
          </tr>
	  <tr>
            <td>Parámetros WMTS</td>
            <td>- <u>tipoCapa</u>: WMTS<br>- <u>urlServicio</u>: url al servicio OGC<br>-
 <u>Identificador de la capa</u>: nombre de la capa OGC<br>- <u>Identificador del MatrixSet:</u>: Sistema de referencia<br>- <u>Descripción de la capa:</u>: nombre en TOC<br>- <u>transparencia</u>: 'false' si es una capa base, 'true' en caso contrario<br>- <u>Formato de imagen a consumir:</u>: image/jpeg<br>- <u>Mostrarse en el TOC:</u>: true/false<br>-  <u>Consultable:</u>: true/false<br>-  <u>Visible:</u>: true/false</td>
          </tr>
           <tr>
            <td colspan="2"><u>Ejemplo: </u><a href='https://mapea-lite.desarrollo.guadaltel.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true'>https://mapea-lite.desarrollo.guadaltel.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true</a></td>
          </tr>
	  <tr>
            <td>Parámetros kml</td>
            <td>- <u>tipoCapa</u>: kml<br>- <u>url</u>: url de la capa<br>-
 <u>Identificador de la capa</u>: nombre del kml<br>- <u>Descripción de la capa:</u>: nombre en TOC<br>- <u>transparencia</u>: indica soporta transparencia. True (no es capa base)/false (es capa base)<br>- <u>Mostrarse en el TOC:</u>: true/false<br>- <u>extract:</u>:control de solicitud de info al kml. true (info desactivada), false (info habilitada)<br></td>
          </tr>
           <tr>
            <td colspan="2"><u>Ejemplo: </u><a href='INCORPORAR URL'>INCORPORAR URL</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>zoom</b></td>
            <td colspan="2">nivel de zoom aplicado</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>nivelZoom</u>: número entero que indica el nivel de zoom a aplicar
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?zoom=6'>http://mapea4-sigc.juntadeandalucia.es/?zoom=6</a></td>
          </tr>

<tr>
            <td rowspan="3"><b>center</b></td>
            <td colspan="2">coordenadas de centrado del mapa. </td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>coordX</u>: coordenada X<br>- <u>coordY</u>: coordY<br>-
 <u>dibujar chincheta</u>: 'false' para solo centrar y 'true' para dibujar una chincheta</td>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?center=235061.9,4141933.04*true&zoom=6'>http://mapea4-sigc.juntadeandalucia.es/?center=235061.9,4141933.04*true&zoom=6</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>label</b></td>
            <td colspan="2">cadena de texto que será visualizada como texto html en un popup en el centro del mapa o en las coordenadas indicadas mediante center</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>texto</u>: texto a mostrar. soporta código html
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?label=texto con <b>html</b>'>http://mapea4-sigc.juntadeandalucia.es/?label=texto con \<b>html\</b></a></td>
          </tr>
<tr>
            <td rowspan="3"><b>bbox</b></td>
            <td colspan="2">encuadre de visualización del mapa</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>minX</u>: coordenada menor eje X<br>- <u>minY</u>: coordenada menor eje Y<br>- <u>maxX</u>: coordenada mayor eje X<br>- <u>maxY</u>: coordenada mayor eje Y
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?bbox=323020.1,4126873.2,374759.9,4152013.3'>http://mapea4-sigc.juntadeandalucia.es/?bbox=323020.1,4126873.2,374759.9,4152013.3</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>maxextent</b></td>
            <td colspan="2">máxima extensión permitida; a diferencia del bbox, no se dibujará el mapa fuera de los límites establecidos</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>minX</u>: coordenada menor eje X<br>- <u>minY</u>: coordenada menor eje Y<br>- <u>maxX</u>: coordenada mayor eje X<br>- <u>maxY</u>: coordenada mayor eje Y
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?maxextent=323020.1,4126873.2,374759.9,4152013.3'>http://mapea4-sigc.juntadeandalucia.es/?maxextent=323020.1,4126873.2,374759.9,4152013.3</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>controls</b></td>
            <td colspan="2">controles a incluir en el mapa, la petición <a href='https://api-ign-lite.desarrollo.guadaltel.es/api-core/api/actions/controls'>https://api-ign-lite.desarrollo.guadaltel.es/api-core/api/actions/controls</a>, devuelve los disponibles</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>Pueden incluirse los siguientes controles, separados por coma:<br>
- <u>scale</u>: escala numérica <br>
- <u>scaleLine</u>: escala gráfica<br>
- <u>panzoom</u>: control de zoom<br>
- <u>panzoombar</u>: control de zoom con barra de nivel<br>
- <u>getfeatureinfo</u>: consulta de información sobre capas<br>
- <u>rotate</u>: rotación del mapa<br>
- <u>backgroundlayers</u>: selector de capa basea<br>
- <u>location</u>: centrado en la posición del usuario<br>
  :bulb: Más información en <a href='https://github.com/administradorcnig/APICore/wiki/Controles-b%C3%A1sicos'>Controles básicos</a>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='https://api-ign-lite.desarrollo.guadaltel.es/api-core/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers'>https://api-ign-lite.desarrollo.guadaltel.es/api-core/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>Plugins</b></td>
            <td colspan="2">añade otras herramientas al mapa, la petición <a href='https://api-ign-lite.desarrollo.guadaltel.es/api-core/api/actions/plugins'>https://api-ign-lite.desarrollo.guadaltel.es/api-core/api/actions/controls</a>, devuelve los disponibles</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>Pueden añadirse las siguientes utilidades:<br>
- <u>attributions</u>: Habilita la visualización de atribuciones de las capas del mapa <br>
- <u>ignsearch</u>: Habilita las búsquedas de direcciones y topónimos sobre los servicios del IGN. Incluye utilidad de geocodificación inversa<br>
- <u>mousesrs</u>: Muestra las coordenadas del ratón sobre el mapa y sistema de referencia<br>
- <u>sharemap</u>: Habilita la compartición de la visión actual del mapa<br>
- <u>toc</u>: Tabla de contenidos simple para la activación/desactivación de la visualización de capas<br>
- <u>xylocator</u>: Herramienta para localizar unas coordenadas sobre el mapa, dadas en un sisema de referencia determinado<br>
- <u>zoomextent</u>: Habilita la realización de zoom a la extensión del mapa<br>
  :bulb: Más información en <a href='https://github.com/administradorcnig/APICore/wiki/Plugins'>Plugins</a>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='https://mapea-lite.desarrollo.guadaltel.es/api-core/?&ignsearch=gn*10*municipio,poblacion*true*false*TL*true***&attributions=1*10000*Instituto%20Geogr&aacute;fico%20Nacional*https://www.ign.es/&sharemap=https://mapea-lite.desarrollo.guadaltel.es/api-core/*BR*Compartir%20URL*%C2%A1Copiado!*OK*Copiar&xylocator=TL&zoomextent=TL&mousesrs=BL*Muestra%20coordenadas*EPSG:4326*WGS84*6&toc=TR*false'>https://mapea-lite.desarrollo.guadaltel.es/api-core/?&ignsearch=gn*10*municipio,poblacion*true*false*TL*true***&attributions=1*10000*Instituto%20Geogr&aacute;fico%20Nacional*https://www.ign.es/&sharemap=https://mapea-lite.desarrollo.guadaltel.es/api-core/*BR*Compartir%20URL*%C2%A1Copiado!*OK*Copiar&xylocator=TL&zoomextent=TL&mousesrs=BL*Muestra%20coordenadas*EPSG:4326*WGS84*6&toc=TR*false</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>projection</b></td>
            <td colspan="2">permite configurar el sistema de referencia en el cual se visualiza el mapa. </td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>EPSG</u>: código EPSG a utilizar<br>
- <u>unidades</u>: 'm' para metros y 'd' para grados
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?layers=WMS*Capa%20wms*http://www.ideandalucia.es/wms/mta400r_2008?*MTA400*false&projection=EPSG:4326*d'>http://mapea4-sigc.juntadeandalucia.es/?layers=WMS*Capa%20wms*http://www.ideandalucia.es/wms/mta400r_2008?*MTA400*false&projection=EPSG:4326*d</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>geosearch</b></td>
            <td colspan="2">buscador de elementos espaciales a través de un servicio de Geobúsquedas. </td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>urlGB</u>: url del servicio de geobúsquedas<br>
- <u>core</u>: core del servicio sobre el que realizar las consultas<br>
- <u>manejador</u>: manejador del core indicado<br>
  :bulb: Si no se indica un servicio/core distinto, se usará el de por defecto del SIGC
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?geosearch=http://geobusquedas-sigc.juntadeandalucia.es/*sigc*/search'>http://mapea4-sigc.juntadeandalucia.es/?geosearch=http://geobusquedas-sigc.juntadeandalucia.es/*sigc*/search</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>geosearchbylocation</b></td>
            <td colspan="2">buscador de elementos espaciales cercano a la posición del usuario</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>urlCompleta</u>: url del servicio de geobúsquedas, incluido core y manejador<br>
- <u>distancia</u>: radio de búsqueda en metros<br>
:bulb: Si no se indica alguno de los parámetros, se tomarán los de por defecto
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?geosearchbylocation=500'>http://mapea4-sigc.juntadeandalucia.es/?geosearchbylocation=500</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>searchstreet</b></td>
            <td colspan="2">control para búsqueda de direcciones</td>
          </tr>
<tr>
            <td>Parámetros</td>
            <td>- <u>codigoINE</u>: indicar el código INE de un municipio para filtrar las búsqueda por el mismo<br>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?searchstreet?searchstreet=41091'>http://mapea4-sigc.juntadeandalucia.es/?searchstreet=41091</a></td>
          </tr>
        </tbody>
      </table>


El API puede ser integrado en paǵinas web mediante el uso de iframes.
A través del API REST se puede incluir un visualizador interactivo en cualquier página web sin necesidad de disponer de conocimientos específicos en programación ni en el ámbito de los SIG. Para ello únicamente es necesario que el usuario configure el mapa a visualizar a través de una URL:

**INCORPORAR EJEMPLO**

Esto puede integrarse directamente en un iframe:

```html
<iframe height="350px" width="500px" src="**INCORPORAR EJEMPLO**"></iframe>
```
> :bulb: <a> En la mayoría de los mapas, puede utilizarse cualquier tamaño de iframe, pero para la correcta visualización y funcionamiento del mismo cuando hay bastantes controles, el tamaño mínimo de este iframe debe de ser width="600" height="400" </a>



Cabe destacar que el uso de iframes conlleva limitaciones en el acceso al DOM del mismo, así como de políticas de origen. 
