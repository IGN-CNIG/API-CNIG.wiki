# Conexiones a base de datos
En los properties de api-ign (api-ign-parent/src/main/filters) se encuentran tres propiedades relativas a la securización del servicio:
-  database.whitelist. Lista de dominios permitidos separados por ;
-  database.blacklist. Lista de dominios no permitidos separados por ;
-  database.list. Tipo de lista que se va a usar. Los valores posibles son white y black.

Esto se tendrá que modificar dentro del .war generado tras la compilación.

Por otro lado, se tiene que configurar el nombre de la base de datos, contraseña,... Eso se encuentra en el archivo [config-databases.properties](https://github.com/IGN-CNIG/API-CNIG/blob/develop/api-ign-database/src/main/resources/properties/config-databases.properties)
```
datasource.names=nomenclator
datasource.hosts=*******
datasource.ports=5432
datasource.bds=*******
datasource.usernames=*******
datasource.passwords=*******


#Comunes
datasource.driverClassName=org.postgresql.Driver
datasource.hibernate.dialect=org.hibernate.spatial.dialect.postgis.PostgisDialect
datasource.maxPoolSize=3
```

# Configuración de la conexión (smtp), envío de emails.
El servicio de correo se puede configurar en los properties según el entorno de despliegue (api-ign-parent/src/main/filters), las propiedades configurables son las siguientes:
-  smtp.host: host de la pasarela que usa el servicio de correo.
-  smtp.port: puerto de la pasarela que usa el servicio de correo.
-  smtp.user: usuario de la pasarela si requiere autenticación con usuario y contraseña.
-  smtp.password: contraseña de la pasarela si requiere autenticación con usuario y contraseña.
-  smtp.remitente: dirección de correo que aparecerá en el email como remitente.