# Modelo
 
En esta sección igualmente usaremos [PgAdmin 4, Version 4.15](https://www.pgadmin.org/docs/pgadmin4/4.15/index.html), como herramienta para el trabajo con el DBMS PostgreSQL Versión 12.

Especificamente, para nuestro caso de estudio con la aplicación [SIMS](https://sales-inventory-management.herokuapp.com/users/login/?next=/), mostraremos como actualizar el campo **quantity ** de la tabla **home_inventory** a traves del uso de [Triggers](https://www.postgresql.org/docs/12/sql-createtrigger.html), en sintesis,  nuestro disparador, se encargará de actualizar el campo quantity, esto depende de la acción que se ejecute sobre la tabla **home_transaction_line_detail** ,en sintesis, se evaluará:
* En caso de INSERT ó UPDATE, el trigger disminuira el valor del campo quantity de la tabla home_inventory, de acuerdo al valor del campo inventory_quantity que se este insertando ó actualizando.
* En caso de DELETE, el trigger aumentara el valor del campo quantity en la tabla home_inventory, de acuerdo al valor del campo inventory_quantity del registro correspondiente que este siendo objeto de eliminación.

