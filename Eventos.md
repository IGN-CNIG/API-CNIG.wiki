Los eventos son disparadores que permiten al programador conocer cuándo ha ocurrido un suceso determinado, de manera que pueda actuar en consecuencia. Existen un conjunto de eventos disponibles para su uso, así como [mecanismos para gestionarlos.](https://github.com/administradorcnig/APICore/wiki/Gesti%C3%B3n-de-eventos)

**Asociados al mapa y a las capas**

Evento | Descripción
---|---
M.evt.ADDED_LAYER | Se ha añadido una capa
M.evt.ADDED_WFS | Se ha añadido una capa WFS
M.evt.ADDED_WMT | Se ha añadido una capa WMTS
M.evt.ADDED_KML | Se ha añadido una capa KML
M.evt.LOAD | Sobre capa vectorial: Se han cargado los features de la capa
M.evt.ADDED_WMS | Se ha añadido una capa WMS 	
M.evt.COMPLETED  | Se ha completado la definición interna del mapa. Requiere capa base
M.evt.CHANGE | Ha cambiado la proyección del mapa
M.evt.CLICK | Se ha hecho click en el mapa (captura coordenadas)
M.evt.CHANGE_STYLE | *Sobre capa vectorial: Ha cambiado el estilo de la capa/ *Sobre feature: Ha cambiado el estilo del feature.