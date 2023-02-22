# Conexiones a base de datos
En los properties de api-ign (api-ign-parent/src/main/filters) se encuentran tres propiedades relativas a la securización del servicio:
-  database.whitelist. Lista de dominios permitidos separados por ;
-  database.blacklist. Lista de dominios no permitidos separados por ;
-  database.list. Tipo de lista que se va a usar. Los valores posibles son white y black.

Esto se tendrá que modificar dentro del .war generado tras la compilación.

# Configuración de la conexión (smtp), envío de emails.
El servicio de correo se puede configurar en los properties según el entorno de despliegue (api-ign-parent/src/main/filters), las propiedades configurables son las siguientes:
-  smtp.host: host de la pasarela que usa el servicio de correo.
-  smtp.port: puerto de la pasarela que usa el servicio de correo.
-  smtp.user: usuario de la pasarela si requiere autenticación con usuario y contraseña.
-  smtp.password: contraseña de la pasarela si requiere autenticación con usuario y contraseña.
-  smtp.remitente: dirección de correo que aparecerá en el email como remitente.