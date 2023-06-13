La API provee de un servicio rest que, mediante una url, permite construir un visualizador sin conocimientos previos. El visualizador puede ser incrustado en cualquier web mediante un iframe.

Por tanto, mediante parámetros en la url podremos configurar un mapa, siendo los parámetros posibles a configurar: 

# **Parámetro layers**
Indica la(s) capa(s) a cargar.

**Capa WMS**
- tipoCapa: WMS
- nombreLeyenda: nombre que aparecerá en la leyenda
- urlServicio: url del servicio
- nombreCapa: nombre de la capa
- transparente: 'false' si es una capa base, 'true' en caso contrario
- tiledo: 'true' si queremos dividir la capa en tiles, 'false' en caso contrario
- userMaxExtent: extensión máxima dada por el usuario
- version: versión de la capa
- Mostrarse en el TOC: true/false
- Consultable: true/false
- Visible: true/false

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*false**1.3.0*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5">https://componentes.cnig.es/api-core/?layers=WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5</a>

**Capa WMTS**
- tipoCapa: WMTS
- urlServicio: url del servicio
- nombreCapa: identificador de la capa en el servicio Capabilities
- Identificador del MatrixSet: sistema de referencia
- Descripción de la capa: nombre en TOC
- Transparente: 'false' si es una capa base, 'true' en caso contrario
- Formato de imagen a consumir: image/jpeg
- Mostrarse en el TOC: true/false
- Consultable: true/false
- Visible: true/false

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5</a>

**Capa KML**
- tipoCapa: KML
- nombreCapa: nombre del KML
- urlServicio: url de la capa
- extract: control de solicitud de info al kml. 'false' (info desactivada), 'true' (info habilitada)
- Etiquetas: true/false
- Visible: true/false

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=KML*Delegaciones%20IGN*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*true*true">https://componentes.cnig.es/api-core/?layers=KML*Delegaciones%20IGN*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*true*true</a>

**Capa TMS**
- tipoCapa: TMS
- nombreCapa: identificador de la capa
- urlServicio: url del servicio
- Visible: true/false
- Transparente: true/false
- tileGridMaxZoom: indica el valor máximo de zoom a poder visualizar (los zooms superiores se generan aumentando el último).

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=TMS*TMSBaseIGN*https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg*true*false*17">https://componentes.cnig.es/api-core/?layers=TMS*TMSBaseIGN*https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg*true*false*17</a>

**Capa XYZ**
- tipoCapa: XYZ
- NombreCapa: identificador de la capa
- urlServicio: url del servicio
- Visible: true/false
- Transparente: true/false

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=XYZ*PNOA-MA*https://tms-pnoa-ma.idee.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg*true*false">https://componentes.cnig.es/api-core/?layers=XYZ*PNOA-MA*https://tms-pnoa-ma.idee.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg*true*false</a>

**Capa WFS**
- tipoCapa: WFS / WFST
- nombreLeyenda: nombre que aparecerá en la leyenda
- url: url del servicio
- namespace:name: nombre de la capa con namespace
- geometry: tipo de geometría, MPOINT, MLINE o MPOLYGON
- ids: identificadores por los que queremos filtrar los features
- cql: sentencia CQL para filtrar los features
- style: base64 del estilo a aplicar (se crea el estilo en JavaScript y se llama al método serialize)

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=WFST*Campamentos*http://geostematicos-sigc.juntadeandalucia.es/geoserver/sepim/ows?*sepim:campamentos*MPOINT">https://componentes.cnig.es/api-core/?layers=WFST*Campamentos*http://geostematicos-sigc.juntadeandalucia.es/geoserver/sepim/ows?*sepim:campamentos*MPOINT</a>

**Capa OSM**
- tipoCapa: OSM

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=OSM">https://componentes.cnig.es/api-core/?layers=OSM</a>

**Capa MVT**
- tipoCapa: MVT
- urlServicio: url de la capa
- nombreCapa: nombre del MVT
- Proyección: SRS usado por la capa

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=MVT*https://ahocevar.com/geoserver/gwc/service/tms/1.0.0/ne:ne_10m_admin_0_countries@EPSG%3A900913@pbf/{z}/{x}/{-y}.pbf*vectortile">https://componentes.cnig.es/api-core/?layers=MVT*https://ahocevar.com/geoserver/gwc/service/tms/1.0.0/ne:ne_10m_admin_0_countries@EPSG%3A900913@pbf/{z}/{x}/{-y}.pbf*vectortile</a>

**Capa GeoJSON**
- tipoCapa: GeoJSON
- nombreCapa: nombre del GeoJSON
- urlServicio: url de la capa
- extract: control de solicitud de info al GeoJSON. 'false' (info desactivada), 'true' (info habilitada)
- style: base64 del estilo a aplicar (se crea el estilo en JavaScript y se llama al método serialize)

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true">https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true</a>
<br>
Ejemplo con el parámetro style: <a
        href="https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true*eyJwYXJhbWV0ZXJzIjpbeyJmaWxsIjp7ImNvbG9yIjoicmdiYSgyNTUsIDI1NSwgMjU1LCAwLjQpIiwib3BhY2l0eSI6MC40fSwic3Ryb2tlIjp7ImNvbG9yIjoiI0ZGRDczMyIsIndpZHRoIjoxLjV9LCJyYWRpdXMiOjV9XSwiZGVzZXJpYWxpemVkTWV0aG9kIjoiKChzZXJpYWxpemVkUGFyYW1ldGVycykgPT4gTS5zdHlsZS5TaW1wbGUuZGVzZXJpYWxpemUoc2VyaWFsaXplZFBhcmFtZXRlcnMsICdNLnN0eWxlLlBvbHlnb24nKSkifQ==">
        https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true*eyJwYXJhbWV0ZXJzIjpbeyJmaWxsIjp7ImNvbG9yIjoicmdiYSgyNTUsIDI1NSwgMjU1LCAwLjQpIiwib3BhY2l0eSI6MC40fSwic3Ryb2tlIjp7ImNvbG9yIjoiI0ZGRDczMyIsIndpZHRoIjoxLjV9LCJyYWRpdXMiOjV9XSwiZGVzZXJpYWxpemVkTWV0aG9kIjoiKChzZXJpYWxpemVkUGFyYW1ldGVycykgPT4gTS5zdHlsZS5TaW1wbGUuZGVzZXJpYWxpemUoc2VyaWFsaXplZFBhcmFtZXRlcnMsICdNLnN0eWxlLlBvbHlnb24nKSkifQ==</a>

**Capa OGCAPIFeatures**
- tipoCapa: OGCAPIFeatures
- nombreLeyenda: nombre que aparecerá en la leyenda
- urlServicio: url al servicio OGCAPIFeatures
- nombreCapa: nombre de la capa OGCAPIFeatures
- límite: límite de features a mostrar en la capa
- bbox: filtro para mostrar los resultados de un bbox específico
- id: filtro por ID para un feature
- offset: determina desde que número comenzará a leer los features
- formato: formato de respuesta de los objetos geográficos
- estilo: estilo en Base64 para aplicar a la capa
- filtrosCondicionales: filtro de condiciones literales

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=OSM,OGCAPIFeatures*Capa*https://api-features.idee.es/collections/*hidrografia/Falls*30***10*json*eyJwYXJhbWV0ZXJzIjpbeyJyYWRpdXMiOjUsImZpbGwiOnsiY29sb3IiOiJvcmFuZ2UiLCJvcGFjaXR5IjoiMC44In0sInN0cm9rZSI6eyJjb2xvciI6InJlZCIsIndpZHRoIjoxfX1dLCJkZXNlcmlhbGl6ZWRNZXRob2QiOiIoKHNlcmlhbGl6ZWRQYXJhbWV0ZXJzKSA9PiBNLnN0eWxlLlNpbXBsZS5kZXNlcmlhbGl6ZShzZXJpYWxpemVkUGFyYW1ldGVycywgJ00uc3R5bGUuUG9pbnQnKSkifQ==">https://componentes.cnig.es/api-core/?layers=OSM,OGCAPIFeatures*Capa*https://api-features.idee.es/collections/*hidrografia/Falls*30***10*json*eyJwYXJhbWV0ZXJzIjpbeyJyYWRpdXMiOjUsImZpbGwiOnsiY29sb3IiOiJvcmFuZ2UiLCJvcGFjaXR5IjoiMC44In0sInN0cm9rZSI6eyJjb2xvciI6InJlZCIsIndpZHRoIjoxfX1dLCJkZXNlcmlhbGl6ZWRNZXRob2QiOiIoKHNlcmlhbGl6ZWRQYXJhbWV0ZXJzKSA9PiBNLnN0eWxlLlNpbXBsZS5kZXNlcmlhbGl6ZShzZXJpYWxpemVkUGFyYW1ldGVycywgJ00uc3R5bGUuUG9pbnQnKSkifQ==</a>

**Capa MBTiles**
- tipoCapa: MBTiles
- nombreLeyenda: nombre que aparecerá en la leyenda
- urlServicio: url al servicio MBTiles
- nombreCapa: nombre de la capa MBTiles
- Transparente: 'false' si es una capa base, 'true' en caso contrario
- Visible: true/false
- opacidad: opacidad de la capa
- maxZoomLevel: zoom máximo aplicable a la capa
- maxExtent: máxima extensión de la capa
- tileSize: tamaño de la tesela

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=MBTiles*LEGEND*URL*NAME*TRANSPARENT*VISIBILITY*OPACITY*MAXZOOMLEVEL*MAXEXTENT*TILESIZE">https://componentes.cnig.es/api-core/?layers=MBTiles*LEGEND*URL*NAME*TRANSPARENT*VISIBILITY*OPACITY*MAXZOOMLEVEL*MAXEXTENT*TILESIZE</a>

**Capa MBTilesVector**
- tipoCapa: MBTilesVector
- nombreLeyenda: nombre que aparecerá en la leyenda
- urlServicio: url al servicio MBTilesVector
- nombreCapa: nombre de la capa MBTilesVector
- Visible: true/false
- tileSize: tamaño de la tesela
- style: base64 del estilo a aplicar (se crea el estilo en JavaScript y se llama al método serialize)

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=MBTilesVector*LEGEND*URL*NAME*VISIBILITY*TILESIZE*STYLE">https://componentes.cnig.es/api-core/?layers=MBTilesVector*LEGEND*URL*NAME*VISIBILITY*TILESIZE*STYLE</a>

# **Parámetro zoom**
Nivel de zoom aplicado.
- nivelZoom: número entero que indica el nivel de zoom a aplicar

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5</a>

# **Parámetro center**
Coordenadas de centrado del mapa. 
- coordX: coordenada X
- coordY: coordenada Y
- dibujar chincheta: 'false' para solo centrar y 'true' para dibujar una chincheta

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544*true&zoom=5">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544*true&zoom=5</a>

# **Parámetro label**
Cadena de texto que será visualizada como texto html en un popup en el centro del mapa o en las coordenadas indicadas mediante center.
- texto: texto a mostrar (soporta código html) 

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5&label=Centro">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5&label=Centro</a>

# **Parámetro bbox**
Encuadre de visualización del mapa.
- minX: coordenada menor eje X
- minY: coordenada menor eje Y
- maxX: coordenada mayor eje X
- maxY: coordenada mayor eje Y 

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&zoom=5&bbox=-682582.6625866239,4477528.242889054,-651702.1031594126,4508408.802316265">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&zoom=5&bbox=-682582.6625866239,4477528.242889054,-651702.1031594126,4508408.802316265</a>

# **Parámetro maxextent**
Máxima extensión permitida; a diferencia del bbox, no se dibujará el mapa fuera de los límites establecidos.
- minX: coordenada menor eje X
- minY: coordenada menor eje Y
- maxX: coordenada mayor eje X
- maxY: coordenada mayor eje Y 

Ejemplo: <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5&maxextent=96388.1179,3959795.9442,621889.9370,4299792.1070">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5&maxextent=96388.1179,3959795.9442,621889.9370,4299792.1070</a>

# **Parámetro controls**
Controles a incluir en el mapa, la petición <a href="https://componentes.cnig.es/api-core/api/actions/controls">https://componentes.cnig.es/api-core/api/actions/controls</a>, devuelve los disponibles.
Pueden incluirse los siguientes controles, separados por coma:
- scale: escala numérica
- scaleLine: escala gráfica
- panzoom: control de zoom
- panzoombar: control de zoom con barra de nivel
- getfeatureinfo: consulta de información sobre capas
- rotate: rotación del mapa
- backgroundlayers: selector de capa base
- location: centrado en la posición del usuario
<br>:bulb: Más información en <a href='../wiki/Controles-b%C3%A1sicos'>Controles básicos</a>

Ejemplo: <a href="https://componentes.cnig.es/api-core/?controls=location">https://componentes.cnig.es/api-core/?controls=location</a>

# **Parámetro plugins**
Añade otras herramientas al mapa, la petición <a href="https://componentes.cnig.es/api-core/api/actions/plugins">https://componentes.cnig.es/api-core/api/actions/plugins</a>, devuelve los disponibles.

- <u>attributions</u>: Habilita la visualización de atribuciones de las capas del mapa.<br>
- <u>backimglayer</u>: Plugin que permite la elección de capas de fondo mediante imágenes o thumbnails.<br>
- <u>beautytoc</u>: Plugin que permite consultar la cobertura de vuelo sobre la vista.<br>
- <u>buffer</u>: Plugin que permite el cálculo de áreas de influencia sobre geometrías que se van dibujando sobre la vista.<br>
- <u>comparepanel</u>: Recopila los comparadores.<br>
- <u>contactlink</u>: Plugin que provee de enlaces a sitios, redes sociales y correos institucionales.<br>
- <u>fulltoc</u>: Plugin que permite gestionar y cargar wms y wmts y configurar opacidad, estilos, visibilidad y consulta de metadatos.<br>
- <u>geometrydraw</u>: Plugin que permite el dibujo y edición de geometrías sobre un mapa, así como su descarga.<br>
- <u>georefimage</u>: Plugin que permite la descarga de la imagen georeferenciada que se muestra en pantalla.<br>
- <u>ignsearch</u>: Habilita las búsquedas de direcciones y topónimos sobre los servicios del IGN. Incluye utilidad de geocodificación inversa.<br>
- <u>ignsearchlocator</u>: Plugin que permite la búsqueda de Direcciones postales y Topónimos.<br>
- <u>infocatastro</u>: Plugin que muestra la referencia catastral para un punto y provee de enlace a la información de la DGC.<br>
- <u>infocoordinates</u>: Plugin que muestra las coordenadas de los puntos que se van señalando en el mapa.<br>
- <u>information</u>: Plugin que muestra información GetFeatureInfo mediante activación de plugin.<br>
- <u>lyrcompare</u>: Plugin que permite comparar varias capas sobre una cartografía base.<br>
- <u>measurebar</u>: Herramienta de medición de áreas y distancias.<br>
- <u>mirrorpanel</u>: Plugin que permite comparar varias capas dividiendo la pantalla en varias partes.<br>
- <u>mousesrs</u>: Muestra las coordenadas del ratón sobre el mapa y sistema de referencia.<br>
- <u>overviewmap</u>: Mapa de localización sobre la vista.<br>
- <u>popup</u>: Plugin que muestra información sobre el visor y acceso al manual de uso.<br>
- <u>predefinedzoom</u>: Plugin que permite centrar la vista en un área predefinida.<br>
- <u>printermap</u>: Plugin que permite imprimir el mapa mostrado.<br>
- <u>rescale</u>: Utilidad que permite hacer zoom a partir de valores introducidos por el usuario.<br>
- <u>selectiondraw</u>: Plugin que permite dibujar geometrías y obtenerlas al terminar para ser mostradas o para lanzar filtros espaciales.<br>
- <u>selectionzoom</u>: Plugin que permite la elección de una capa de fondo mediante previsualización de las posibles capas.<br>
- <u>sharemap</u>: Habilita la compartición de la visión actual del mapa.<br>
- <u>timeline</u>: Plugin de línea del tiempo.<br>
- <u>toc</u>: Tabla de contenidos simple para la activación/desactivación de la visualización de capas.<br>
- <u>topographicprofile</u>: Muestra la topografía de una zona marcada por el usuario.<br>
- <u>transparency</u>: Plugin que permite aplicar un efecto de transparencia a la capa seleccionada.<br>
- <u>vectors</u>: Plugin que permite el dibujo y edición de geometrías sobre un mapa, así como su descarga.<br>
- <u>viewhistory</u>: Plugin que permite navegar entre las vistas visitadas del mapa (anterior y posterior).<br>
- <u>viewmanagement</u>: Plugin que permite utilizar diferentes herramientas de zoom.<br>
- <u>xylocator</u>: Herramienta para localizar unas coordenadas sobre el mapa, dadas en un sistema de referencia determinado.<br>
- <u>zoomextent</u>: Plugin que permite realizar zoom con una caja sobre el mapa.<br>
- <u>zoompanel</u>: Plugin que ofrece diferentes herramientas de zoom.<br>
  :bulb: Más información en <a href='../wiki/Plugins'>Plugins</a>

Ejemplo: <a href="https://componentes.cnig.es/api-core/?popup">https://componentes.cnig.es/api-core/?popup</a>


<table>
             <tbody>
          <tr>
            <th scope="col"><b>Parámetro</b></th>
            <th colspan="2" scope="col"><b>Descripción</b></th>
          </tr>
<tr>
            <td rowspan="25"><b>layers</b></td>
            <td colspan="2">indica la(s) capa(s) a cargar</td>
</tr> 
<tr>
            <td>Parámetros WMS</td>
            <td>- <u>tipoCapa</u>: WMS<br>- <u>nombreLeyenda</u>: nombre que aparecerá en la leyenda<br>- 
 <u>urlServicio</u>: url del servicio<br>- 
 <u>nombreCapa</u>: nombre de la capa<br>- 
 <u>Transparente</u>: 'false' si es una capa base, 'true' en caso contrario<br>- 
 <u>tiled</u>: 'true' si queremos dividir la capa en tiles, 'false' en caso contrario<br>- 
 <u>userMaxExtent</u>: extensión máxima dada por el usuario<br>- 
 <u>version</u>: versión de la capa<br>- 
<u>Mostrarse en el TOC</u>: true/false<br>- 
<u>Consultable</u>: true/false<br>- 
<u>Visible</u>: true/false</td>
</tr>
<tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*false**1.3.0*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5">https://componentes.cnig.es/api-core/?layers=WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5</a>
</tr>
<tr>
            <td>Parámetros WMTS</td>
            <td>- <u>tipoCapa</u>: WMTS<br>- <u>urlServicio</u>: url del servicio<br>-
 <u>nombreCapa</u>: identificador de la capa en el servicio Capabilities<br>- <u>Identificador del MatrixSet</u>: sistema de referencia<br>- <u>Descripción de la capa</u>: nombre en TOC<br>- <u>Transparente</u>: 'false' si es una capa base, 'true' en caso contrario<br>- <u>Formato de imagen a consumir</u>: image/jpeg<br>- <u>Mostrarse en el TOC</u>: true/false<br>-  <u>Consultable</u>: true/false<br>-  <u>Visible</u>: true/false</td>
</tr>
<tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5</a></td>
</tr>
	  <tr>
            <td>Parámetros KML</td>
            <td>- <u>tipoCapa</u>: KML<br>-  
            <u>nombreCapa</u>: nombre del KML<br>- 
            <u>urlServicio</u>: url de la capa<br>-
            <u>extract</u>: control de solicitud de info al kml. 'false' (info desactivada), 'true' (info habilitada)<br>-
            <u>Etiquetas</u>: true/false<br>- 
            <u>Visible</u>: true/false</td>
          </tr>
           <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=KML*Delegaciones%20IGN*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*true*true">https://componentes.cnig.es/api-core/?layers=KML*Delegaciones%20IGN*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*true*true</a></td>
          </tr>
           <tr>
            <td>Parámetros TMS</td>
            <td>- <u>tipoCapa</u>: TMS<br>-  
            <u>nombreCapa</u>: identificador de la capa<br>- 
            <u>urlServicio</u>: url del servicio<br>-
            <u>Visible</u>: true/false<br>- 
            <u>Transparente</u>: true/false<br>- 
            <u>tileGridMaxZoom</u>: indica el valor máximo de zoom a poder visualizar (los zooms superiores se generan aumentando el último).</td>
          </tr>
           <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=TMS*TMSBaseIGN*https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg*true*false*17">https://componentes.cnig.es/api-core/?layers=TMS*TMSBaseIGN*https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg*true*false*17</a></td>
          </tr>
           <tr>
            <td>Parámetros XYZ</td>
            <td>- <u>tipoCapa</u>: XYZ<br>-  
            <u>NombreCapa</u>: identificador de la capa<br>- 
            <u>urlServicio</u>: url del servicio<br>-
            <u>Visible</u>: true/false<br>- 
            <u>Transparente</u>: true/false</td>
          </tr>
           <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=XYZ*PNOA-MA*https://tms-pnoa-ma.idee.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg*true*false">https://componentes.cnig.es/api-core/?layers=XYZ*PNOA-MA*https://tms-pnoa-ma.idee.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg*true*false</a></td>
          </tr>
          <tr>
            <td>Parámetros WFS</td>
            <td>- <u>tipoCapa</u>:  WFS / WFST<br>-  
            <u>nombreLeyenda</u>: nombre que aparecerá en la leyenda<br>- 
            <u>url</u>: url del servicio<br>-
            <u>namespace:name</u>: nombre de la capa con namespace<br>-
            <u>geometry</u>: tipo de geometría, MPOINT, MLINE o MPOLYGON<br>- 
            <u>ids</u>: identificadores por los que queremos filtrar los features<br>-
            <u>cql</u>: sentencia CQL para filtrar los features<br>-
            <u>style</u>: base64 del estilo a aplicar (se crea el estilo en JavaScript y se llama al método serialize)</td>
          </tr>
           <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=WFST*Campamentos*http://geostematicos-sigc.juntadeandalucia.es/geoserver/sepim/ows?*sepim:campamentos*MPOINT">https://componentes.cnig.es/api-core/?layers=WFST*Campamentos*http://geostematicos-sigc.juntadeandalucia.es/geoserver/sepim/ows?*sepim:campamentos*MPOINT</a></td>
          </tr>
<tr>
            <td>Parámetros OSM</td>
           <td>- <u>tipoCapa</u>: OSM</td>
          </tr>
           <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=OSM">https://componentes.cnig.es/api-core/?layers=OSM</a></td>
          </tr>
</tr>
<tr>
            <td>Parámetros MVT</td>
           <td>- <u>tipoCapa</u>: MVT<br>
		    - <u>urlServicio</u>: url de la capa<br> 
            - <u>nombreCapa</u>: nombre del MVT<br>
            - <u>Proyección</u>: SRS usado por la capa<br></td>
          </tr>
           <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=MVT*https://ahocevar.com/geoserver/gwc/service/tms/1.0.0/ne:ne_10m_admin_0_countries@EPSG%3A900913@pbf/{z}/{x}/{-y}.pbf*vectortile">https://componentes.cnig.es/api-core/?layers=MVT*https://ahocevar.com/geoserver/gwc/service/tms/1.0.0/ne:ne_10m_admin_0_countries@EPSG%3A900913@pbf/{z}/{x}/{-y}.pbf*vectortile</a></td>
          </tr>
</tr>
<tr>
            <td>Parámetros GeoJSON</td>
            <td>- <u>tipoCapa</u>: GeoJSON<br>-  
            <u>nombreCapa</u>: nombre del GeoJSON<br>- 
            <u>urlServicio</u>: url de la capa<br>-
            <u>extract</u>: control de solicitud de info al GeoJSON. 'false' (info desactivada), 'true' (info habilitada)<br>-
            <u>style</u>: base64 del estilo a aplicar (se crea el estilo en JavaScript y se llama al método serialize)</td>
          </tr>
           <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true*">https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true*</a>
<br>
<u>Ejemplo con el parámetro style:</u> <a
        href="https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true*eyJwYXJhbWV0ZXJzIjpbeyJmaWxsIjp7ImNvbG9yIjoicmdiYSgyNTUsIDI1NSwgMjU1LCAwLjQpIiwib3BhY2l0eSI6MC40fSwic3Ryb2tlIjp7ImNvbG9yIjoiI0ZGRDczMyIsIndpZHRoIjoxLjV9LCJyYWRpdXMiOjV9XSwiZGVzZXJpYWxpemVkTWV0aG9kIjoiKChzZXJpYWxpemVkUGFyYW1ldGVycykgPT4gTS5zdHlsZS5TaW1wbGUuZGVzZXJpYWxpemUoc2VyaWFsaXplZFBhcmFtZXRlcnMsICdNLnN0eWxlLlBvbHlnb24nKSkifQ==">
        https://componentes.cnig.es/api-core/?layers=GeoJSON*provincias*https://github.com/codeforgermany/click_that_hood/raw/main/public/data/spain-provinces.geojson*true*eyJwYXJhbWV0ZXJzIjpbeyJmaWxsIjp7ImNvbG9yIjoicmdiYSgyNTUsIDI1NSwgMjU1LCAwLjQpIiwib3BhY2l0eSI6MC40fSwic3Ryb2tlIjp7ImNvbG9yIjoiI0ZGRDczMyIsIndpZHRoIjoxLjV9LCJyYWRpdXMiOjV9XSwiZGVzZXJpYWxpemVkTWV0aG9kIjoiKChzZXJpYWxpemVkUGFyYW1ldGVycykgPT4gTS5zdHlsZS5TaW1wbGUuZGVzZXJpYWxpemUoc2VyaWFsaXplZFBhcmFtZXRlcnMsICdNLnN0eWxlLlBvbHlnb24nKSkifQ==</a>
</td>
          </tr>
<tr>
            <td>Parámetros OGCAPIFeatures</td>
                        <td>- <u>tipoCapa</u>: OGCAPIFeatures<br>- <u>nombreLeyenda</u>: nombre que aparecerá en la leyenda<br>- 
  <u>urlServicio</u>: url al servicio OGCAPIFeatures<br>- 
 <u>nombreCapa</u>: nombre de la capa OGCAPIFeatures<br>- 
 <u>límite</u>: límite de features a mostrar en la capa<br>- 
 <u>bbox</u>: filtro para mostrar los resultados de un bbox específico<br>- 
 <u>id</u>: filtro por ID para un feature<br>- 
 <u>offset</u>: determina desde que número comenzará a leer los features<br>- 
<u>formato</u>: formato de respuesta de los objetos geográficos<br>- 
<u>estilo</u>: estilo en Base64 para aplicar a la capa<br>- 
<u>filtrosCondicionales</u>: filtro de condiciones literales</td>
</tr>
<tr>
<td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=OSM,OGCAPIFeatures*Capa*https://api-features.idee.es/collections/*hidrografia/Falls*30***10*json*eyJwYXJhbWV0ZXJzIjpbeyJyYWRpdXMiOjUsImZpbGwiOnsiY29sb3IiOiJvcmFuZ2UiLCJvcGFjaXR5IjoiMC44In0sInN0cm9rZSI6eyJjb2xvciI6InJlZCIsIndpZHRoIjoxfX1dLCJkZXNlcmlhbGl6ZWRNZXRob2QiOiIoKHNlcmlhbGl6ZWRQYXJhbWV0ZXJzKSA9PiBNLnN0eWxlLlNpbXBsZS5kZXNlcmlhbGl6ZShzZXJpYWxpemVkUGFyYW1ldGVycywgJ00uc3R5bGUuUG9pbnQnKSkifQ==">https://componentes.cnig.es/api-core/?layers=OSM,OGCAPIFeatures*Capa*https://api-features.idee.es/collections/*hidrografia/Falls*30***10*json*eyJwYXJhbWV0ZXJzIjpbeyJyYWRpdXMiOjUsImZpbGwiOnsiY29sb3IiOiJvcmFuZ2UiLCJvcGFjaXR5IjoiMC44In0sInN0cm9rZSI6eyJjb2xvciI6InJlZCIsIndpZHRoIjoxfX1dLCJkZXNlcmlhbGl6ZWRNZXRob2QiOiIoKHNlcmlhbGl6ZWRQYXJhbWV0ZXJzKSA9PiBNLnN0eWxlLlNpbXBsZS5kZXNlcmlhbGl6ZShzZXJpYWxpemVkUGFyYW1ldGVycywgJ00uc3R5bGUuUG9pbnQnKSkifQ==</a></td>
</tr>
</tr>
<tr>
            <td>Parámetros MBTiles</td>
            <td>- <u>tipoCapa</u>: MBTiles<br> - <u>nombreLeyenda</u>: nombre que aparecerá en la leyenda<br>- 
  <u>urlServicio</u>: url al servicio MBTiles<br>- 
 <u>nombreCapa</u>: nombre de la capa MBTiles<br>- 
 <u>Transparente</u>: 'false' si es una capa base, 'true' en caso contrario<br>- 
 <u>Visible</u>: true/false<br>- 
 <u>opacidad</u>: opacidad de la capa<br>- 
 <u>maxZoomLevel</u>: zoom máximo aplicable a la capa<br>- 
<u>maxExtent</u>: máxima extensión de la capa<br>- 
<u>tileSize</u>: tamaño de la tesela<br></td>
</tr>
<tr>
<td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=MBTiles*LEGEND*URL*NAME*TRANSPARENT*VISIBILITY*OPACITY*MAXZOOMLEVEL*MAXEXTENT*TILESIZE">https://componentes.cnig.es/api-core/?layers=MBTiles*LEGEND*URL*NAME*TRANSPARENT*VISIBILITY*OPACITY*MAXZOOMLEVEL*MAXEXTENT*TILESIZE</a>
<br></td>
</tr>
</tr>
<tr>
            <td>Parámetros MBTilesVector</td>
            <td>- <u>tipoCapa</u>: MBTilesVector<br> - <u>nombreLeyenda</u>: nombre que aparecerá en la leyenda<br>- 
  <u>urlServicio</u>: url al servicio MBTilesVector<br>- 
 <u>nombreCapa</u>: nombre de la capa MBTilesVector<br>- 
 <u>Visible</u>: true/false<br>- 
 <u>tileSize</u>: tamaño de la tesela<br>- 
 <u>style</u>: base64 del estilo a aplicar (se crea el estilo en JavaScript y se llama al método serialize)<br></td>
</tr>
<tr>
<td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=MBTilesVector*LEGEND*URL*NAME*VISIBILITY*TILESIZE*STYLE">https://componentes.cnig.es/api-core/?layers=MBTilesVector*LEGEND*URL*NAME*VISIBILITY*TILESIZE*STYLE</a>
<br></td>
</tr>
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
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544<b>&zoom=5</b></a></td>
          </tr>

<tr>
            <td rowspan="3"><b>center</b></td>
            <td colspan="2">coordenadas de centrado del mapa. </td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>coordX</u>: coordenada X<br>- <u>coordY</u>: coordenada Y<br>-
 <u>dibujar chincheta</u>: 'false' para solo centrar y 'true' para dibujar una chincheta</td>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544*true&zoom=5">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true<b>&center=-1264453.9015709583,4323899.840546544*true</b>&zoom=5</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>label</b></td>
            <td colspan="2">cadena de texto que será visualizada como texto html en un popup en el centro del mapa o en las coordenadas indicadas mediante center</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>texto</u>: texto a mostrar (soporta código html)
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5&label=Centro">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5<b>&label=Centro</b></a></td>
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
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&zoom=5&bbox=-682582.6625866239,4477528.242889054,-651702.1031594126,4508408.802316265">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&zoom=5<b>&bbox=-682582.6625866239,4477528.242889054,-651702.1031594126,4508408.802316265</b></a></td>
          </tr>
<tr>
            <td rowspan="3"><b>maxextent</b></td>
            <td colspan="2">máxima extensión permitida; a diferencia del bbox, no se dibujará el mapa fuera de los límites establecidos</td><a href=""></a></td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>minX</u>: coordenada menor eje X<br>- <u>minY</u>: coordenada menor eje Y<br>- <u>maxX</u>: coordenada mayor eje X<br>- <u>maxY</u>: coordenada mayor eje Y
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5&maxextent=96388.1179,3959795.9442,621889.9370,4299792.1070">https://componentes.cnig.es/api-core/?layers=WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*GoogleMapsCompatible*imagen*true*image/jpeg*true*true*true&center=-1264453.9015709583,4323899.840546544&zoom=5<b>&maxextent=96388.1179,3959795.9442,621889.9370,4299792.1070</b></a></td>
          </tr>
<tr>
            <td rowspan="3"><b>controls</b></td>
            <td colspan="2">controles a incluir en el mapa, la petición <a href='https://componentes.cnig.es/api-core/api/actions/controls'>https://componentes.cnig.es/api-core/api/actions/controls</a>, devuelve los disponibles</a></td>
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
- <u>backgroundlayers</u>: selector de capa base<br>
- <u>location</u>: centrado en la posición del usuario<br>
  :bulb: Más información en <a href='../wiki/Controles-b%C3%A1sicos'>Controles básicos</a>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?controls=location">https://componentes.cnig.es/api-core/?controls=location</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>Plugins</b></td>
            <td colspan="2">añade otras herramientas al mapa, la petición <a href='https://componentes.cnig.es/api-core/api/actions/plugins'>https://componentes.cnig.es/api-core/api/actions/plugins</a>, devuelve los disponibles</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>Pueden añadirse las siguientes utilidades:<br>
- <u>attributions</u>: Habilita la visualización de atribuciones de las capas del mapa.<br>
- <u>backimglayer</u>: Plugin que permite la elección de capas de fondo mediante imágenes o thumbnails.<br>
- <u>beautytoc</u>: Plugin que permite consultar la cobertura de vuelo sobre la vista.<br>
- <u>buffer</u>: Plugin que permite el cálculo de áreas de influencia sobre geometrías que se van dibujando sobre la vista.<br>
- <u>comparepanel</u>: Recopila los comparadores.<br>
- <u>contactlink</u>: Plugin que provee de enlaces a sitios, redes sociales y correos institucionales.<br>
- <u>fulltoc</u>: Plugin que permite gestionar y cargar wms y wmts y configurar opacidad, estilos, visibilidad y consulta de metadatos.<br>
- <u>geometrydraw</u>: Plugin que permite el dibujo y edición de geometrías sobre un mapa, así como su descarga.<br>
- <u>georefimage</u>: Plugin que permite la descarga de la imagen georeferenciada que se muestra en pantalla.<br>
- <u>ignsearch</u>: Habilita las búsquedas de direcciones y topónimos sobre los servicios del IGN. Incluye utilidad de geocodificación inversa.<br>
- <u>ignsearchlocator</u>: Plugin que permite la búsqueda de Direcciones postales y Topónimos.<br>
- <u>infocatastro</u>: Plugin que muestra la referencia catastral para un punto y provee de enlace a la información de la DGC.<br>
- <u>infocoordinates</u>: Plugin que muestra las coordenadas de los puntos que se van señalando en el mapa.<br>
- <u>information</u>: Plugin que muestra información GetFeatureInfo mediante activación de plugin.<br>
- <u>lyrcompare</u>: Plugin que permite comparar varias capas sobre una cartografía base.<br>
- <u>measurebar</u>: Herramienta de medición de áreas y distancias.<br>
- <u>mirrorpanel</u>: Plugin que permite comparar varias capas dividiendo la pantalla en varias partes.<br>
- <u>mousesrs</u>: Muestra las coordenadas del ratón sobre el mapa y sistema de referencia.<br>
- <u>overviewmap</u>: Mapa de localización sobre la vista.<br>
- <u>popup</u>: Plugin que muestra información sobre el visor y acceso al manual de uso.<br>
- <u>predefinedzoom</u>: Plugin que permite centrar la vista en un área predefinida.<br>
- <u>printermap</u>: Plugin que permite imprimir el mapa mostrado.<br>
- <u>rescale</u>: Utilidad que permite hacer zoom a partir de valores introducidos por el usuario.<br>
- <u>selectiondraw</u>: Plugin que permite dibujar geometrías y obtenerlas al terminar para ser mostradas o para lanzar filtros espaciales.<br>
- <u>selectionzoom</u>: Plugin que permite la elección de una capa de fondo mediante previsualización de las posibles capas.<br>
- <u>sharemap</u>: Habilita la compartición de la visión actual del mapa.<br>
- <u>timeline</u>: Plugin de línea del tiempo.<br>
- <u>toc</u>: Tabla de contenidos simple para la activación/desactivación de la visualización de capas.<br>
- <u>topographicprofile</u>: Muestra la topografía de una zona marcada por el usuario.<br>
- <u>transparency</u>: Plugin que permite aplicar un efecto de transparencia a la capa seleccionada.<br>
- <u>vectors</u>: Plugin que permite el dibujo y edición de geometrías sobre un mapa, así como su descarga.<br>
- <u>viewhistory</u>: Plugin que permite navegar entre las vistas visitadas del mapa (anterior y posterior).<br>
- <u>viewmanagement</u>: Plugin que permite utilizar diferentes herramientas de zoom.<br>
- <u>xylocator</u>: Herramienta para localizar unas coordenadas sobre el mapa, dadas en un sistema de referencia determinado.<br>
- <u>zoomextent</u>: Plugin que permite realizar zoom con una caja sobre el mapa.<br>
- <u>zoompanel</u>: Plugin que ofrece diferentes herramientas de zoom.<br>
  :bulb: Más información en <a href='../wiki/Plugins'>Plugins</a>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href="https://componentes.cnig.es/api-core/?ignsearch">https://componentes.cnig.es/api-core/?ignsearch</td>
          </tr>
        </tbody>
      </table>


## API iframe

La API puede ser integrada en páginas web mediante el uso de iframes.
A través de la API REST se puede incluir un visualizador interactivo en cualquier página web sin necesidad de disponer de conocimientos específicos en programación ni en el ámbito de los SIG. Para ello únicamente es necesario que el usuario configure el mapa a visualizar a través de una URL:

```
http://componentes.cnig.es/api-core/visor.jsp
```

Esto puede integrarse directamente en un iframe:

```html
 <iframe height="600px" width="500px" src="http://componentes.cnig.es/api-core/visor.jsp"></iframe>
```
> :bulb: <a> En la mayoría de los mapas, puede utilizarse cualquier tamaño de iframe, pero para la correcta visualización y funcionamiento del mismo cuando hay bastantes controles, el tamaño mínimo de este iframe debe de ser width="600" height="400" </a>



Cabe destacar que el uso de iframes conlleva limitaciones en el acceso al DOM del mismo, así como de políticas de origen. 
