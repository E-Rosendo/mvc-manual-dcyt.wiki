**Validación a traves de Triggers**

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

```sql
CREATE OR REPLACE FUNCTION comparar_passwords() RETURNS TRIGGER AS $comparar_passwords$
  DECLARE
  BEGIN

    IF (TG_OP = 'INSERT' OR (TG_OP = 'UPDATE')) THEN

       IF (NEW.password=NEW.passwordconfirm) THEN
       		RETURN NEW;
       END IF;
	
    ELSEIF (TG_OP = 'DELETE') THEN
       RETURN NULL;
    
    END IF;
  END;
$comparar_passwords$ LANGUAGE plpgsql;

CREATE TRIGGER comparar_passwords BEFORE INSERT OR UPDATE OR DELETE
    ON tbempresa FOR EACH ROW 
    EXECUTE PROCEDURE comparar_passwords();

```

```sql
insert into tbempresa values(2,'ANGELICA GARCIA','ANGE','BARQUISIMETO','0444-8521458',						'0455-9874123','angelicagarcia@cobrofacilya.com','','','014789632145',1,1,							'V17852417','mipassword','mipasswor')
```
```sql
ERROR:  la ejecución alcanzó el fin del procedimiento disparador sin encontrar RETURN
CONTEXT:  función PL/pgSQL comparar_passwords()
SQL state: 2F005
```
```sql
insert into tbempresa values(2,'ANGELICA GARCIA','ANGE','BARQUISIMETO','0444-8521458',						'0455-9874123','angelicagarcia@cobrofacilya.com','','','014789632145',1,1,							'V17852417','mipassword','mipassword')