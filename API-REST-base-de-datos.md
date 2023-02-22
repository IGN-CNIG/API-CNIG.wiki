## Conexiones y seguridad
Parámetros de configuración del módulo api-ign-database: [Conexión](https://github.com/IGN-CNIG/API-CNIG/wiki/Conexiones)  

## Obtención de las bases de datos disponibles
Servicio que obtiene las conexiones de bases de datos configuradas en un fichero properties del módulo.
- Tipo de petición, GET. 
- URL: ```http://{dominio}/api-core/api/database```

## Obtención de tablas disponibles
Servicio que obtiene los nombres de las tablas que contienen información geográfica de una base de datos específica.
- Tipo de petición, GET. 
- URL: ```http://{dominio}/api-core/api/database/{baseDatos}/collections```
- Parámetros disponibles: 
  - limit: cantidad de resultados devueltos (valor por defecto 5).
  - offset: offset de la consulta (valor por defecto 0).
  - token: Indica si la base de datos se corresponde con un token con los datos de conexión (true) o si es el nombre de una configurada (false), (valor por defecto false). No se recomienda el uso de token en entornos de producción.

## Obtención de los campos de una tabla
Servicio que obtiene los nombres y tipo de dato de una tabla y base de datos específicas.

- Tipo de petición, GET. 
- URL: ```http://{dominio}/api-core/api/database/{nombreBD}/attributes/{nombreTabla}```
- schema: Nombre del esquema al que pertenece la tabla.
- limit: Cantidad de resultados devueltos (valor por defecto 5).
- offset: offset de la consulta (valor por defecto 0).
- token: Indica si la base de datos se corresponde con un token con los datos de conexión (true) o si es el nombre de una configurada (false), (valor por defecto false). No se recomienda el uso de token en entornos de producción.

## Obtención de los datos filtrados de una tabla
Servicio que obtiene los datos filtrados, si hubiera filtros, de una tabla y base de datos específicas.

- Tipo de petición, GET. 
- URL: ```http://{dominio}/api-core/api/database/{nombreBD}/attributes/{nombreTabla}```
- schema: Nombre del esquema al que pertenece la tabla.
- limit: Cantidad de resultados devueltos (valor por defecto 5).
- offset: offset de la consulta (valor por defecto 0).
- token: Indica si la base de datos se corresponde con un token con los datos de conexión (true) o si es el nombre de una configurada (false), (valor por defecto false). No se recomienda el uso de token en entornos de producción.
- formato: formato en el que se quieren recibir los datos. Los formatos disponibles son wkt, kml, gml (solo para versión de postgresql >= 10.0), geojson, mvt (devuelve un pbf)(solo para versión de postgis >= 3.0.0). El valor por defecto es wkt.
- consumible: indica si los resultados se van a consumir directamente o no. true (los datos de paginación no aparecen y se devuelve directamente el listado de elementos o en el formato indicado), false (los datos de paginación aparecen junto con la lista de elementos con el formato correspondiente). Valor por defecto: false. El formato mvt es siempre consumible aunque el parámetro sea false.
- bbox: filtro geométrico de la extensión en la que deben contenidos los features con el formato minx, miny, minz(opcional), maxx, maxy, maxz(opcional).
- bbox-crs: srid del bbox (valor por defecto 4326).
- aliasgeom: alias para la columna de la geometría (valor por defecto: geometry).

Para el uso de filtros hay que pasarlos cómo parámetros con el formato: nombreColumna=valor

## Obtención de los datos de una tabla (SQL – Consulta personalizada)
Servicio que realiza una consulta personalizada de una tabla y base de datos específicas.

- Tipo de petición, GET. 
- URL: ```http://{dominio}/api-core/api/database/{nombreBD}/attributes/{nombreTabla}```
- schema: Nombre del esquema al que pertenece la tabla (valor por defecto public).
- select: Clausula SELECT de la consulta (sin incluir la palabra clave select, se añade posteriormente al montar la consulta). Valor por defecto * ej: select=id,nombre,localidad,trabajadores
- where: Clausula WHERE de la consulta (sin incluir la palabra clave where, se añade posteriormente al montar la consulta). En caso de filtrar con un like/ilike los % se deben poner como * ya que el carácter % en una url esta reservado para el encode. ej: where=nombre like '*al*'
- groupby: Clausula GROUP BY de la consulta (sin incluir la palabra clave group by, se añade posteriormente al montar la consulta). ej: groupby=localidad
- having: Clausula HAVING de la consulta (sin incluir la palabra clave having, se añade posteriormente al montar la consulta). No se tiene en cuenta si no hay group by. ej: having=sum(trabajadores) > 100
- orderby: Clausula ORDER BY de la consulta (sin incluir la palabra clave order by, se añade posteriormente al montar la consulta). ej: orderby=localidad desc
- limit: Clausula LIMIT de la consulta (sin incluir la palabra clave limit, se añade posteriormente al montar la consulta). ej: limit=100
- offset: Clausula OFFSET de la consulta (sin incluir la palabra clave offset, se añade posteriormente al montar la consulta). ej: offset=100
- token: Indica si la base de datos se corresponde con un token con los datos de conexión (true) o si es el nombre de una configurada (false), (valor por defecto false). No se recomienda el uso de token en entornos de producción.

## Obtención de datos de una base de datos (SQL – Consulta nativa)
Servicio que realiza una consulta nativa directamente en la base de datos especificada.

- Tipo de petición, GET. 
- URL: ```http://{dominio}/api-core/api/database/{nombreBD}```
- query: Cadena con la consulta sql nativa que se quiere realizar. (Parámetro obligatorio)
- token: Indica si la base de datos se corresponde con un token con los datos de conexión (true) o si es el nombre de una configurada (false), (valor por defecto false). No se recomienda el uso de token en entornos de producción.

## Obtención de datos sobre una capa
Servicio que realiza un filtrado sobre una capa en formato geojson.

- Tipo de petición, GET. 
- URL: ```http://{dominio}/api-core/api/database/{nombreBD}/layerfilter```
- layer: Geojson representativo de la capa para el filtrado. El geojson debe estar escapado para que el servicio reconozca los caracteres especiales.
- select: Clausula SELECT de la consulta (sin incluir la palabra clave select, se añade posteriormente al montar la consulta). Valor por defecto * ej: select=id,nombre,localidad,geometry
- where: Clausula WHERE de la consulta (sin incluir la palabra clave where, se añade posteriormente al montar la consulta). En caso de filtrar con un like/ilike los % se deben poner como * ya que el carácter % en una url esta reservado para el encode. ej: where=nombre like '*al*'
- groupby: Clausula GROUP BY de la consulta (sin incluir la palabra clave group by, se añade posteriormente al montar la consulta). ej: groupby=localidad
- having: Clausula HAVING de la consulta (sin incluir la palabra clave having, se añade posteriormente al montar la consulta). No se tiene en cuenta si no hay group by. ej: having=sum(trabajadores) > 100
- orderby: Clausula ORDER BY de la consulta (sin incluir la palabra clave order by, se añade posteriormente al montar la consulta). ej: orderby=localidad desc
- limit: Clausula LIMIT de la consulta (sin incluir la palabra clave limit, se añade posteriormente al montar la consulta). ej: limit=100
- offset: Clausula OFFSET de la consulta (sin incluir la palabra clave offset, se añade posteriormente al montar la consulta). ej: offset=100
- formato: formato en el que se quieren recibir los datos. Los formatos disponibles son wkt, kml, gml (solo para versión de postgresql >= 10.0), geojson, mvt (devuelve un pbf)(solo para versión de postgis >= 3.0.0). El valor por defecto es geojson.
- token: Indica si la base de datos se corresponde con un token con los datos de conexión (true) o si es el nombre de una configurada (false), (valor por defecto false). No se recomienda el uso de token en entornos de producción.

## Conformance
Servicio que obtiene enlaces a las especificaciones de ogc api features que cumplen los servicios de la api.

- Tipo de petición, GET. 
- URL: ```http://{dominio}/api-core/api/database/conformance```