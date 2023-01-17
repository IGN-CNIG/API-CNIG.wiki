Se pueden establecer **filtros** que permiten comprobar si los elementos (features) cumplen o no con determinadas condiciones. Los filtros pueden aplicarse de dos formas diferentes:

Lo más común es **aplicarlos sobre capas vectoriales del mapa**, de modo que apliquen a los features de la misma. Estos filtros se ejecutan **en memoria**, es decir, estando la capa cargada ya con todos sus features en el cliente, establecer un filtro **no supone realizar ninguna nueva petición al servidor**.

Hay que tener en cuenta que una vez se aplica un filtro a una capa, este es efectivo **hasta que el mismo se elimine o se modifique**, por lo que a todos los efectos, es como si la capa tuviese únicamente aquellos features que cumplen el filtro: dibujado en el mapa, recorrido por sus features, etc.

La segunda forma de usar un filtro es **ejecutándolo sobre un array de features**. Eso nos devolverá una lista únicamente con los features que cumplen el filtro. Más adelante se mostrarán ejemplos de ambos casos.

Los filtros actualmente implementados son:

**Filtros alfanuméricos**
Filtro | Descripción 
--- | --- |
filter.AND | Condición Y


M.filter.OR | Condición O
-- | --
M.filter.NOT | Condición NO
M.filter.EQUAL | Condición IGUAL
M.filter.LIKE | Condición de PATRÓN
M.filter.LT | Condición MENOR QUE
M.filter.GT | Condición MAYOR QUE
M.filter.LTE | Condición MENOR O IGUAL QUE
M.filter.GTE | Condición MAYOR O IGUAL QUE



