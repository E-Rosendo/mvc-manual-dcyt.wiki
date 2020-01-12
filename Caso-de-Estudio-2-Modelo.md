# Modelo
 
En esta sección igualmente usaremos [PgAdmin 4, Version 4.15](https://www.pgadmin.org/docs/pgadmin4/4.15/index.html), como herramienta para el trabajo con el DBMS PostgreSQL Versión 12.

Especificamente, para nuestro caso de estudio con la aplicación [SIMS](https://sales-inventory-management.herokuapp.com/users/login/?next=/), mostraremos como actualizar el campo **quantity ** de la tabla **home_inventory** a traves del uso de [Triggers](https://www.postgresql.org/docs/12/sql-createtrigger.html), en sintesis,  nuestro disparador, se encargará de actualizar el campo quantity, de acuerdo al valor que vendria de la aplicación, donde se indica en la sección de Checkout, que seria la cantidad que se esta despachando.
