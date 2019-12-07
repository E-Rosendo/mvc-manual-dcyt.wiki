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


Para el trabajo a nivel del Modelo, usaremos el aplicativo pgadmin4, nativo para el uso de este tipo de base de datos, el cual no es limitativo, ya que pueden usar el de su preferencia para trabajar con PostgreSQL.
Como pueden observar en la definición de la tabla **tbempresa**, hemos usado tipos de datos personalizados, aprovechando los [Dominios](https://www.postgresql.org/docs/12/domains.html) que nos proporciona PostgreSQL. 

**Dominio d_email**

En primera instancia haremos mención al tipo d_email, el cual se definió de la siguiente manera:


```sql
CREATE DOMAIN d_email AS character varying(100)
  CHECK ( value ~ '^[a-zA-Z0-9.!#$%&''*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$' );
```

En este Dominio, hemos definido la validación en la que aprovecharemos para que la BD realice la validación del formato de datos en que debe almacenarse un e-mail, sacando provecho al [Pattern Matching](https://www.postgresql.org/docs/12/functions-matching.html).


Para probar este dominio simularemos la que realizaria el gestor de base de datos, cuando se intente registrar tipo de este dato:

```sql
select cast('javiermendezcobrafacilya.com' as d_email);
```

Como pueden observar, se escribio deliberadamente de forma errada la direccion de correo obviando el simbolo @, por lo que al ejecutar el anterior SQL, este arrojara el siguiente error:

```sql
ERROR:  el valor para el dominio d_email viola la restricción «check» «d_email_check»
SQL state: 23514
```

Ahora bien, realizaremos otra muestra, con el e-mail escrito de manera correcta
```sql
select cast('javiermendez@cobrafacilya.com' as d_email);
```
Para lo cual arroja lo siguiente:
```sql
Successfully run. Total query runtime: 74 msec.
1 rows affected.
```
d-email 
--- |
character varying(12)|
javiermendez@cobrafacilya.com|
1

**Dominio d_ci_rif**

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
