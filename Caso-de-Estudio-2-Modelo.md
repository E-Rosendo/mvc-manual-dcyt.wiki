# Modelo
 
En esta sección igualmente usaremos [PgAdmin 4, Version 4.15](https://www.pgadmin.org/docs/pgadmin4/4.15/index.html), como herramienta para el trabajo con el DBMS PostgreSQL Versión 12.

Especificamente, para nuestro caso de estudio con la aplicación [SIMS](https://sales-inventory-management.herokuapp.com/users/login/?next=/), mostraremos como actualizar el campo **quantity ** de la tabla **home_inventory** a traves del uso de [Triggers](https://www.postgresql.org/docs/12/sql-createtrigger.html), en sintesis,  nuestro disparador, se encargará de actualizar el campo quantity, esto depende de la acción que se ejecute sobre la tabla **home_transaction_line_detail** ,en sintesis, se evaluará:
* En caso de INSERT ó UPDATE, el trigger disminuira el valor del campo quantity de la tabla **home_inventory**, de acuerdo al valor del campo **inventory_quantity** que se este insertando ó actualizando.
* En caso de DELETE, el trigger aumentara el valor del campo quantity en la tabla **home_inventory**, de acuerdo al valor del campo **inventory_quantity** del registro correspondiente que este siendo objeto de eliminación.
Nuestro trigger estará definido de la siguiente manera:

```sql
CREATE TRIGGER tgr_actualizar_cantidad BEFORE INSERT OR UPDATE OR DELETE
    ON home_transaction_line_detail FOR EACH ROW 
    EXECUTE PROCEDURE actualizar_cantidad();
```

Y la función asociada a la que hace el llamado el trigger **tgr_actualizar_cantidad** seria:

```sql
CREATE OR REPLACE FUNCTION actualizar_cantidad() RETURNS TRIGGER AS $actualizar_cantidad$
  DECLARE
  BEGIN

    IF (TG_OP = 'INSERT' OR TG_OP = 'UPDATE') THEN
	
       		UPDATE home_inventory SET quantity=quantity-NEW.inventory_quantity WHERE id=NEW.inventory_id;
			RETURN NEW;
			
    ELSEIF (TG_OP = 'DELETE') THEN
			UPDATE home_inventory SET quantity=quantity+OLD.inventory_quantity WHERE id=OLD.inventory_id;
       	RETURN OLD;
    END IF;
  END;
$actualizar_cantidad$ LANGUAGE plpgsql;
```


