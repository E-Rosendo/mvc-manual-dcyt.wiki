[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 1. CobraFacilYa](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-CobraFacilYa) » [Modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Modelo)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &emsp; &emsp;   &nbsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>


Para esta sección, nos centraremos en el estudio de la tabla **tbempresa** de la aplicación [cobrafacilya.com](http://cobrafacilya.com), la cual la trabajaremos sobre una bd en PostgreSQL 12 y la cual posee la siguiente estructura:

```sql
create table tbempresa 
(
  idemp                d_identificador ,
  nombre                      d_text80 ,
  alias                       d_text12 ,
  direccion                  d_text300 ,
  telefono1                  d_nro_tlf ,
  telefono2                  d_nro_tlf ,
  email                        d_email ,
  contacto                    d_text80 ,
  observaciones              d_text300 ,
  nrocuenta                   d_text12 ,
  tipocuenta          d_emp_tipocuenta ,
  tipodescarga      d_emp_tipodescarga ,
  ci_rif                      d_ci_rif ,
  "password"                  d_text20 ,
  passwordconfirm             d_text20 ,
 constraint pk_tbempresa primary key (idemp)
);
```
Para el trabajo a nivel del Modelo, usaremos el aplicativo [PgAdmin 4, Version 4.15](https://www.pgadmin.org/docs/pgadmin4/4.15/index.html), nativo para el uso de esta base de datos, el cual no es limitativo, ya que pueden usar el de su preferencia para trabajar con PostgreSQL.
Como pueden observar en la definición de la tabla **tbempresa**, hemos usado tipos de datos personalizados, aprovechando los [Dominios](https://www.postgresql.org/docs/12/domains.html) que nos proporciona PostgreSQL. 

Un Dominio, es esencialmente un tipo de datos con restricciones opcionales (restricciones en el conjunto de valores permitidos).

# **Dominio _d_ci_rif_**

Para este Dominio, lo definimos de manera que el formato permitido para el campo ci_rif de la table tbeempresa, sea por ejemplo: **G457896512**, donde ademas se validara, que el valor que se desee guardar en este campo, cumpla con las siguientes condiciones:
1. La primera letra debe comenzar solamente por: V, E, J ó G.
2. El resto de los campos debe ser solamente numéricos.

  A continuación le mostramos la definición del dominio d_ci_rif:
```sql
CREATE DOMAIN d_ci_rif  AS character(10)
  CHECK (upper(VALUE) ~ '^[VEJG]+[0-9]+');
```
En este caso, les demostraremos como se cumple la validación que hace el dominio d_ci_rif, para esto ejecutamos la siguente sentencia:
```sql
select cast('T1234567890' as d_ci_rif);
```
El cual arroja el siguiente mensaje de error:
```sql
ERROR:  el valor para el dominio d_ci_rif viola la restricción «check» «d_ci_rif_check»
SQL state: 23514
```
Puesto que se esta iniciando el valor con la letra T, que no se encuentra en el conjunto de [VEJG].

Ahora mostramos la ejecución del siguiente SQL:
```sql
select cast('V1234567890' as d_ci_rif)
```
Cuyo resultado es el siguiente:
```sql
Successfully run. Total query runtime: 74 msec.
1 rows affected.
```
d_ci_rif 
--- |
character varying(10)|
V1234567890|
1

Hay que destacar que lo anterior es una emulación de como manejara la base de datos el no cumplimiento de la restricción definida en el dominio, cuando se intente insertar o actualizar un valor en cualquier campo que se definan como tipo _**d_ci_rif**_.


# **Validación a través de Triggers**

PostgreSQL, permite el uso de la funcionalidad de **Triggers** o **Disparadores**. Un disparador no es otra cosa que una acción definida en una tabla de nuestra base de datos y ejecutada automáticamente por una función programada por nosotros. Esta acción se activará, según la definamos, cuando realicemos un INSERT, un UPDATE ó un DELETE en alguna tabla.

Un disparador se puede definir de las siguientes maneras:

* Para que ocurra *ANTES* de cualquier INSERT,UPDATE ó DELETE
* Para que ocurra *DESPUES* de cualquier INSERT,UPDATE ó DELETE
* Para que se ejecute una sola vez por comando SQL (statement-level trigger)
* Para que se ejecute por cada linea afectada por un comando SQL (row-level trigger)

Esta es la definición del comando SQL que se puede utilizar para definir un disparador en una tabla.
```sql
CREATE TRIGGER nombre { BEFORE | AFTER } { INSERT | UPDATE | DELETE [ OR ... ] }
    ON tabla [ FOR [ EACH ] { ROW | STATEMENT } ]
    EXECUTE PROCEDURE nombre de funcion ( argumentos )
```
Para nuestro caso de estudio, usaremos un Trigger, que valide simplemente que los campos **password** y **passwordconfirm** de la tabla **tbempresa** almacenen siempre el mismo valor para un registro determinado, pero este Trigger ejecutara la funcion **comparar_passwords** antes que se ejecuten las acciones INSERT, UPDATE y DELETE

```sql
CREATE OR REPLACE FUNCTION comparar_passwords() RETURNS TRIGGER AS $comparar_passwords$
  DECLARE
  BEGIN

    IF (TG_OP = 'INSERT' OR (TG_OP = 'UPDATE')) THEN

       IF (NEW.password=NEW.passwordconfirm) THEN
       		RETURN NEW;
		ELSEIF (NEW.password <> NEW.passwordconfirm) THEN
			RETURN NULL;
       END IF;
	
    ELSEIF (TG_OP = 'DELETE') THEN
       RETURN NULL;
    
    END IF;
  END;
$comparar_passwords$ LANGUAGE plpgsql;

```
En el ejemplo anterior, se define la función, a la que se invocara con el uso del trigger, en la que se realizan las comparaciones de los valores de los campos **password** y **passwordconfirm**, haciendo uso del argumento **NEW** y validando que en las acciones de INSERT ó UPDATE, aseguramos que coincidan los valores de los campos, si esto se cumple, la ejecución de la sentencia continuara y se registraran los datos, en caso contrario se detendrá la ejecución y no se guardara ningún dato.

A continuación, se muestra el codigo SQL, donde se crea el disparador:
```sql
CREATE TRIGGER comparar_passwords BEFORE INSERT OR UPDATE OR DELETE
    ON tbempresa FOR EACH ROW 
    EXECUTE PROCEDURE comparar_passwords();
```

Para mostrar el resultado del uso del trigger **comparar_passwords**, les mostramos la siguiente sentencia SQL, en la que intentamos insertar 1 registro a la tabla tbempresa y en donde deliberadamente los valores de los campos **password** y **passwordconfirm** son diferentes:
```sql
insert into tbempresa values(2,'ANGELICA GARCIA','ANGE','BARQUISIMETO','0444-8521458',
'0455-9874123','angelicagarcia@cobrofacilya.com','','','014789632145',1,1,
'V17852417','mipassword','mipasswor')
```
Al ejecutarse la sentencia anterior, arroja el siguiente resultado:
```sql
ERROR:  la ejecución alcanzó el fin del procedimiento disparador sin encontrar RETURN
CONTEXT:  función PL/pgSQL comparar_passwords()
SQL state: 2F005
```

Como la función comparar_passwords devuelve NULL, se detiene el intento de inserción del registro. Ahora bien si modificamos el SQL y colocamos el mismo valor para los campos validados:
```sql
insert into tbempresa values(2,'ANGELICA GARCIA','ANGE','BARQUISIMETO','0444-8521458',						'0455-9874123','angelicagarcia@cobrofacilya.com','','','014789632145',1,1,							'V17852417','mipassword','mipassword')
```
Al ejecutar la sentencia obtenemos que se ejecuta satisfactoriamente y se realiza el registro en la tabla tbempresa, ya que se cumple que los campos **password** y **passwordconfirm** coinciden
```sql
INSERT 0 1

Query returned successfully in 81 msec.
```
Para el caso, cuando se intente actualizar el campo _password _sin actualizar a la vez _passwordconfirm _o viceversa, el resultado de la validación con el trigger, impedira que se lleve a cabo la actualización:
Ejemplo:
```sql
UPDATE tbempresa SET password='nuevovalor123' where idemp=2;

El resultado seria:
UPDATE 0

Query returned successfully in 72 msec.
```
A pesar que en este caso, se intenta cambiar solo el valor del campo _password_, al invocarse el llamado a la función _comparar_passwords _a través del trigger, no se interrumpe la ejecución del comando UPDATE, sino que lo ejecuta pero no permite la actualizacion de los campos, es por esto que en el resultado indica **_UPDATE 0_**.

# **Protección de Datos**

Una de las bondades del esquema MVC, es que al nivel del Modelo, podemos proteger toda la data que vamos a almacenar en la BD de cualquier aplicación, para este caso de estudio mostraremos como a través de funciones en PostgreSQL, podremos  blindar nuestros datos.

Para esto mostraremos las funciones creadas para la Inserción, Actualización y Eliminación de registros de la tabla tbempresa.

## **Inserción de registros de la tabla tbempresa**
```sql

CREATE OR REPLACE FUNCTION "fnc_registra_empresa" (d_identificador,d_text80 ,d_text12,d_text300, d_nro_tlf,d_nro_tlf,d_email,d_text80,d_text300,d_text12,d_emp_tipocuenta,d_emp_tipodescarga,d_ci_rif,d_text20,d_text20) 
RETURNS integer AS
$body$
DECLARE
v_idemp alias for $1;
v_nombre alias for $2;
v_alias alias for $3;
v_direccion alias for $4;
v_telefono1 alias for $5;
v_telefono2 alias for $6;
v_email alias for $7;
v_contacto alias for $8;
v_observaciones alias for $9;
v_nrocuenta alias for $10;
v_tipocuenta alias for $11;
v_tipodescarga alias for $12;
v_ci_rif alias for $13;
v_password alias for $14;
v_passwordconfirm alias for $15;
v_resultado integer;
BEGIN
v_resultado:=0;
 INSERT INTO public.tbempresa (idemp,nombre,"alias",direccion,telefono1,telefono2,email,contacto,observaciones,nrocuenta,tipocuenta ,tipodescarga,ci_rif,"password",passwordconfirm)
 VALUES (v_idemp,v_nombre,v_alias,v_direccion,v_telefono1,v_telefono2,v_email,v_contacto,v_observaciones,v_nrocuenta,v_tipocuenta,v_tipodescarga,v_ci_rif,v_password,v_passwordconfirm);
	GET DIAGNOSTICS v_resultado = ROW_COUNT;
RETURN v_resultado;
END;
$body$
LANGUAGE 'plpgsql' VOLATILE CALLED ON NULL INPUT SECURITY INVOKER;

```
## **Actualización de registros de la tabla tbempresa**

```sql
CREATE OR REPLACE FUNCTION "fnc_actualiza_empresa" (d_identificador,d_text80 ,d_text12,d_text300, d_nro_tlf,d_nro_tlf,d_email,d_text80,d_text300,d_text12,d_emp_tipocuenta,d_emp_tipodescarga,d_ci_rif,d_text20,d_text20) 
RETURNS integer AS
$body$
DECLARE
v_idemp alias for $1;
v_nombre alias for $2;
v_alias alias for $3;
v_direccion alias for $4;
v_telefono1 alias for $5;
v_telefono2 alias for $6;
v_email alias for $7;
v_contacto alias for $8;
v_observaciones alias for $9;
v_nrocuenta alias for $10;
v_tipocuenta alias for $11;
v_tipodescarga alias for $12;
v_ci_rif alias for $13;
v_password alias for $14;
v_passwordconfirm alias for $15;
v_resultado integer;
BEGIN
v_resultado:=0;
 UPDATE tbempresa SET nombre=v_nombre,"alias"=v_alias,direccion=v_direccion,telefono1=V_telefono1,telefono2=v_telefono2,
 					email=v_email,contacto=v_contacto,observaciones=v_observaciones,nrocuenta=v_nrocuenta,
					tipocuenta=v_tipocuenta,tipodescarga=v_tipodescarga,ci_rif=v_ci_rif,"password"=v_password,
					passwordconfirm=v_passwordconfirm
		WHERE	 idemp=v_idemp;
	GET DIAGNOSTICS v_resultado = ROW_COUNT;
RETURN v_resultado;
END;
$body$
LANGUAGE 'plpgsql' VOLATILE CALLED ON NULL INPUT SECURITY INVOKER;

```
## **Eliminación de registros de la tabla tbempresa**
```sql

CREATE OR REPLACE FUNCTION "fnc_elimina_empresa" (d_identificador) 
RETURNS integer AS
$body$
DECLARE
v_idemp alias for $1;
v_resultado integer;
BEGIN
v_resultado:=0;
 DELETE FROM tbempresa WHERE idemp=v_idemp;
	GET DIAGNOSTICS v_resultado = ROW_COUNT;
RETURN v_resultado;
END;
$body$
LANGUAGE 'plpgsql' VOLATILE CALLED ON NULL INPUT SECURITY INVOKER;

```
# **Sugerencias**

Como se mostró en este caso, el uso de las funcionalidades que ofrece PostgreSQL, para garantizar la integridad e independencia de la data, sin intervención directa del aplicativo, puesto que para realizar validaciones de datos mostramos el uso de Dominios y Triggers para este fin, ademas para la manipulación de los datos (Inserciones, Actualizaciones y Eliminaciones) se hizo a través de funciones, con todo esto, logramos la separación de los datos, de acuerdo a lo que sugiere la metodología MVC.