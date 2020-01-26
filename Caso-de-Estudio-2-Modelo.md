[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 2. SIMS](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-2) » [Modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-2-Modelo)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &emsp; &emsp; &nbsp; &emsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

# **Modelo**
 
En esta sección igualmente usaremos [PgAdmin 4, Version 4.15](https://www.pgadmin.org/docs/pgadmin4/4.15/index.html), como herramienta para el trabajo con el DBMS PostgreSQL Versión 12.

Específicamente, para nuestro caso de estudio con la aplicación [SIMS](https://sales-inventory-management.herokuapp.com/users/login/?next=/), haremos uso de las siguientes tablas:
* **home_inventory:** Es la tabla que almacena los datos de artículos que poseen existencia.
```sql
CREATE TABLE public.home_inventory
(
    id integer NOT NULL DEFAULT nextval('home_inventory_id_seq'::regclass),
    pname character varying(255) COLLATE pg_catalog."default" NOT NULL,
    quantity integer NOT NULL,
    measurement character varying(255) COLLATE pg_catalog."default" NOT NULL,
    orginal_price integer NOT NULL,
    profit integer NOT NULL,
    selling_price integer NOT NULL,
    supplier_id integer NOT NULL,
    CONSTRAINT home_inventory_pkey PRIMARY KEY (id),
    CONSTRAINT home_inventory_supplier_id_b03dcb02_fk_home_supplier_id FOREIGN KEY (supplier_id)
        REFERENCES public.home_supplier (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
        DEFERRABLE INITIALLY DEFERRED,
    CONSTRAINT home_inventory_orginal_price_check CHECK (orginal_price >= 0),
    CONSTRAINT home_inventory_profit_check CHECK (profit >= 0),
    CONSTRAINT home_inventory_quantity_check CHECK (quantity >= 0),
    CONSTRAINT home_inventory_selling_price_check CHECK (selling_price >= 0)
)
TABLESPACE pg_default;
```
* **home_transaction:** Almacena los datos de los despachos que se registran. 
```sql
CREATE TABLE public.home_transaction
(
    id integer NOT NULL DEFAULT nextval('home_transaction_id_seq'::regclass),
    cust_name character varying(255) COLLATE pg_catalog."default" NOT NULL,
    quantity_r integer NOT NULL,
    success boolean NOT NULL,
    pid_id integer NOT NULL,
    uid_id integer NOT NULL,
    CONSTRAINT home_transaction_pkey PRIMARY KEY (id),
    CONSTRAINT home_transaction_pid_id_b0426fed_fk_home_inventory_id FOREIGN KEY (pid_id)
        REFERENCES public.home_inventory (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
        DEFERRABLE INITIALLY DEFERRED,
    CONSTRAINT home_transaction_uid_id_d9017f85_fk_auth_user_id FOREIGN KEY (uid_id)
        REFERENCES public.auth_user (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
        DEFERRABLE INITIALLY DEFERRED,
    CONSTRAINT home_transaction_quantity_r_check CHECK (quantity_r >= 0)
) TABLESPACE pg_default;
```
* **home_transaction_line_detail:** Almacena los detalles de los despachos realizados, es decir, aquí es donde queda registrado los datos del articulo y la _**cantidad **_ que ha sido despachada.
```sql
CREATE TABLE public.home_transaction_line_detail
(
    id integer NOT NULL,
    inventory_id integer NOT NULL,
    inventory_quantity integer NOT NULL,
    inventory_price integer NOT NULL,
    supplier_id integer NOT NULL,
    CONSTRAINT pk_transaction_ld PRIMARY KEY (id, inventory_id, supplier_id)
);
```
# **Actualización a través de Triggers**
Nos centraremos en actualizar el campo **quantity** de la tabla **home_inventory** para un articulo especifico, a través del uso de [Triggers](https://www.postgresql.org/docs/12/sql-createtrigger.html), para esto diseñamos un disparador, que se encargará de actualizar el campo **quantity**, para garantizar que este valor tan importante sea manipulado directamente desde la aplicación cuando se realicen registros de despachos, por lo que esto dependerá de la acción que se ejecute sobre la tabla **home_transaction_line_detail** ,en síntesis, se evaluará:
* En caso de INSERT ó UPDATE, el trigger disminuira el valor del campo **quantity** de la tabla **home_inventory**, de acuerdo al valor del campo **inventory_quantity** que se este insertando ó actualizando.
* En caso de DELETE, el trigger aumentara el valor del campo **quantity** en la tabla **home_inventory**, de acuerdo al valor del campo **inventory_quantity** del registro correspondiente que este siendo objeto de eliminación.

A continuación les mostramos la definición del trigger **tgr_actualizar_cantidad** que se definió sobre la tabla **home_transaction_line_detail**:

```sql
CREATE TRIGGER tgr_actualizar_cantidad BEFORE INSERT OR UPDATE OR DELETE
    ON home_transaction_line_detail FOR EACH ROW 
    EXECUTE PROCEDURE actualizar_cantidad();
```

Y la función asociada a la que hace el llamado el trigger **tgr_actualizar_cantidad** es la siguiente:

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
# **Actualización de Datos**
Ahora para el registro de datos de despachos, se realizará mediante la llamada a la función **fnc_registra_despacho** que de acuerdo a los parámetros que son pasados a esta, se ejecuta el registro en las tablas **home_transaction** y **home_transaction_line_detail**:
```sql
CREATE OR REPLACE FUNCTION "fnc_registra_despacho" (integer, character varying, integer,boolean,integer,integer,integer,integer,integer) RETURNS boolean AS
$body$
DECLARE
v_id alias for $1;
v_cust_name alias for $2;
v_quantity_r alias for $3;
v_success alias for $4;
v_pid_id alias for $5;
v_uid_id alias for $6;
v_inventory_id alias for $7;
v_inventory_price alias for $8;
v_supplier_id alias for $9;

BEGIN

 INSERT INTO public.home_transaction (id,cust_name,quantity_r,success, pid_id,uid_id) 
VALUES (v_id, v_cust_name,v_quantity_r,v_success, v_pid_id, v_uid_id);

INSERT INTO public.home_transaction_line_detail (id,inventory_id,inventory_quantity,inventory_price, supplier_id) 
VALUES (v_id,v_inventory_id,v_quantity_r,v_inventory_price, v_supplier_id);

RETURN TRUE;
END;
$body$
LANGUAGE 'plpgsql' VOLATILE CALLED ON NULL INPUT SECURITY INVOKER;
```
Para el registro de un despacho, la aplicación hará la invocación de la función **fnc_registra_despacho**, de la siguiente forma:
```sql
SELECT fnc_registra_despacho (3,'ABASTO IMPERIAL',17,TRUE,1,1,1,93150,1);
```
Antes de la ejecución de la función **fnc_registra_despacho**, se muestra el contenido de las tablas **home_inventory**, **home_transaction **y **home_transaction_line_detail**:

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/inventory1.JPG" align="left" />

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/transaction1.JPG"/>

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/transaction_ld1.JPG"/>

Una vez que es ejecutada el llamado de **fnc_registra_despacho** como se indicó anteriormente, cuando esta función pase a la sección de  realizar el registro sobre la tabla **home_transaction_line_detail**, se ejecutará el trigger **tgr_actualizar_cantidad**, puesto que recuerden que se está realizando una transacción de tipo INSERT.

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/ejecucion_fnc1.JPG" align="left" />

La función retorna el valor TRUE , después de ejecutarse exitosamente.

El campo **quantity** de la tabla **home_inventory** es actualizado con el llamado del trigger **tgr_actualizar_cantidad**, ya que su valor anteriormente era de 150 unidades y como se registró un despacho de 17 unidades, actualiza su valor a 133:

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/inventory22.JPG" align="left" />

Y se observa la actualización de las tablas de despacho **home_transaction**y **home_transaction_line_detail**

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/transaction22.JPG"/>

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/transaction_ld2.JPG"/>

# **Conclusiones**
Como el anterior caso de estudio, quisimos reflejar que se puede lograr la separación de capas, como sugiere MVC, haciendo de igual manera de la aplicación de funcionalidades que nos ofrece el DBMS PostgreSQL, tanto para garantizar la integridad de datos cruciales para la empresa, como se mostró con el uso de triggers para actualizar la tabla de inventario **home_inventory**, cuando se registra un despacho, así como también la manipulación de datos, como en el caso de inserciones de registros en las tablas **home_transaction** y **home_transaction_line_detail** cuando ocurre el registro de un despacho.
Todo esto es solo una pequeña muestra de lo que podemos lograr a nivel de la base de datos para garantizar la integridad y seguridad de los datos y que pueda traspolarse estas sugerencias mostradas a cualquier DBMS para lograr el mismo objetivo.