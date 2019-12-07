Para esta sección, nos centraremos en el estudio de la tabla **tbempresa **de la aplicación [cobrafacilya.com](http://cobrafacilya.com), la cual la trabajaremos sobre una bd en PostgreSQL 12 y la cual posee la siguiente estructura:

```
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
Para el trabajo con el trabajo a nivel del Modelo, usaremos el aplicativo pgadmin4