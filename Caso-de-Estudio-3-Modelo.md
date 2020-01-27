[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 3. TaskList](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-3) » [Modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-3-Modelo)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp;&emsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

Para este tercer caso de estudio, usaremos nuevamente  el IDE [PgAdmin 4, Version 4.15](https://www.pgadmin.org/docs/pgadmin4/4.15/index.html), como herramienta para el desarrollo de querys con el DBMS PostgreSQL Versión 12.

En esta ocasión centraremos nuestro caso en la tabla **tasks**, que es la estructura que se encargara del almacenamiento de las tareas definidas en la aplicación, a continuación mostraremos la estructura:

```sql
CREATE TABLE tasks (
	id BIGINT NOT NULL ,
	user_id BIGINT NOT NULL,
	body TEXT NOT NULL COLLATE pg_catalog."default",
	created_at TIMESTAMP NULL DEFAULT NULL,
	updated_at TIMESTAMP NULL DEFAULT NULL,
	CONSTRAINT pk_id_tasks PRIMARY KEY (id)
);
create INDEX tasks_user_id_foreign on tasks (user_id);

```
# **Uso de Secuencias**

En esta oportunidad mostraremos como generar el valor de la clave primaria para la tabla **tasks**, lo cual consistirá en crear una [secuencia](https://www.postgresql.org/docs/current/sql-createsequence.html), que almacenara el valor que sera asignado al campo **id** y así evitar que el calculo de este valor se realice en la aplicación. A continuación mostraremos la definición de la secuencia:

```sql
create sequence seq_tasks minvalue 0 maxvalue 9999999999999999 start 0 cycle;
```

# **Actualización de Datos**
**Inserción de Datos**

En este caso de igual manera realizaremos la definición de funciones para la inserción de datos en la tabla **tasks**, que sera llamada a través del **Controlador** de la aplicación con sus respectivos parámetros para que se realice en su momento el registro de los datos que ingrese el usuario a través de la **Vista**. La definición de nuestra función es la siguiente:

```sql
CREATE OR REPLACE FUNCTION "fnc_insert_tasks" (bigint, bigint, text,timestamp,timestamp) 
RETURNS integer AS
$body$
DECLARE
v_id alias for $1;
v_user_id alias for $2;
v_body alias for $3;
v_created alias for $4;
v_updated alias for $5;
v_resultado integer;
BEGIN
v_resultado:=0;
 INSERT INTO public.tasks ("id",user_id,body,created_at,updated_at)
 VALUES (v_id,v_user_id,v_body,v_created,v_updated);
	GET DIAGNOSTICS v_resultado = ROW_COUNT;
RETURN v_resultado;
END;
$body$
LANGUAGE 'plpgsql' VOLATILE CALLED ON NULL INPUT SECURITY INVOKER;

```
En la función que se definió, recibirá como parámetros desde la aplicación los valores para los campos: _**user_id, body, created_at y updated_at**_, mientras que el valor del campo **_id_**, se establecerá de acuerdo al valor que le corresponde y que sera administrado por la secuencia **seq_tasks**; aquí presentamos como ejemplo el llamado a la función:

```sql

select fnc_insert_tasks(nextval('seq_tasks'),1,'Desarrollo de Api','2020-01-10','2020-01-10');
select fnc_insert_tasks(nextval('seq_tasks'),2,'Corrección del manual','2020-01-18','2020-01-19');

```

Como pueden observar, se asigna el valor al campo **id** mediante el llamado a la función **nextval**, que devolverá el siguiente valor que le corresponde a la secuencia **seq_tasks** y al mismo tiempo guarda el valor dentro de esta secuencia, hasta que se invoque nuevamente el llamada a la función **nextval**. Para este caso de estudio, definimos el valor inicial de la secuencia con el valor 0, por lo que al invocarse por primera vez el **nextval('seq_tasks')**, devolverá el valor 1 y guardara este mismo valor 1 en la secuencia.

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/tasks1.JPG" align="left" />



**Actualización de Datos**

Mostramos la definición de la función **fnc_update_tasks**, para actualizar la tabla **tasks**, cuando se realice el llamado desde el **Controlador**

```sql
CREATE OR REPLACE FUNCTION "fnc_update_tasks" (bigint, bigint, text,timestamp,timestamp) 
RETURNS integer AS
$body$
DECLARE
v_id alias for $1;
v_user_id alias for $2;
v_body alias for $3;
v_created alias for $4;
v_updated alias for $5;
v_resultado integer;
BEGIN
v_resultado:=0;
 UPDATE tasks SET id=v_id, user_id=v_user_id, body=v_body, created_at=v_created,updated_at=v_updated
		WHERE	 id=v_id;
	GET DIAGNOSTICS v_resultado = ROW_COUNT;
RETURN v_resultado;
END;
$body$
LANGUAGE 'plpgsql' VOLATILE CALLED ON NULL INPUT SECURITY INVOKER;
```
Estado de la tabla **tasks**

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/tasks2.JPG" align="left" />

Para fines demostrativos realizaremos la simulación del llamado a esta función:

```sql
select fnc_update_tasks(3,5,'Actualizar funciones de BD','2020-01-18','2020-01-22');
```
Donde podremos observar la actualización en la tabla **tasks**:

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/tasks3.JPG" align="left" />

# **Conclusiones**
Como pudieron observar, en este caso de estudios, se enfoco la protección de los datos del aplicativo, haciendo uso de las funcionalidades que nos ofrece el DBMS PostgreSQL, dejando del lado de la base de datos todo lo concerniente a la manipulación de los datos, de manera de cumplir con el objetivo que plantea la metodología MVC.