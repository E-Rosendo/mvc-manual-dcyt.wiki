[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 3. TaskList](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-3) » [Modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-3-Modelo)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp;&emsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

Para este tercer caso de estudio, usaremos nuevamente  el IDE [PgAdmin 4, Version 4.15](https://www.pgadmin.org/docs/pgadmin4/4.15/index.html), como herramienta para el desarrollo de querys con el DBMS PostgreSQL Versión 12.

En esta ocasión centraremos nuestro caso en la tabla **tasks**, que es la estructura que se encargara del almacenamiento de las tareas definidas en la aplicación, a continuación mostraremos la estructura:

```sql
CREATE TABLE tasks (
	id INTEGER NOT NULL ,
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

En este caso de igual manera realizaremos la definición de funciones para la inserción de datos en la tabla tasks, que sera llamada a través del **Controlador **de la aplicación con sus respectivos parámetros para que se realice en su momento el registro de los datos que ingrese el usuario a través de la **Vista**
