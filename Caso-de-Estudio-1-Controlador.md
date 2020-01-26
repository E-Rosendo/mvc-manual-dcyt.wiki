[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 1. CobraFacilYa](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-CobraFacilYa) » [Controlador](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Controlador)
<span style="float: right">
&emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &nbsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

Continuando con el análisis del apartado de registro de empresas del caso de estudio, analizaremos el código presente en el archivo *Ctrlr.php* ya que la información recolectada en el formulario presente en la vista se envía para ser procesada por este archivo. A continuación, se muestra un extracto del código presente en este archivo:


```php
require_once 'APP_Config.php'
require_once 'class.JS_Parameters.php'

$P= new JS_Parameters($_POST);
$Entity = substr($P->Op,0,4);
if ($Entity === 'CLI_')
    $Result = $Cliente->Ctrlr($P);
elseif ($Entity === 'EMP_')
    $Result = $Empresa->Ctrlr($P);
elseif ($Entity === 'BCO_')
    Result = $Banco-> Ctrlr($P);
```

Se puede apreciar que en este archivo se recibe la información [Vista](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Vista) contenida en la variable `$_POST`, seguidamente identifica la entidad del [Modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Modelo) a la cual debe modificar y  utiliza la sentencia `if` para direccionar correctamente la información de la solicitud realizada.


Debido a que el estudio de este caso esta enfocado en la entidad **Empresa**, revisaremos ahora el código relacionado con la clase empresa y el método Ctrlr. A continuacion, se muestra el codigo:

```php
class Empresa extends PHP_OBJECT
{
    function __construct($idEMP){
        parent::__construct();
        $this->idEMP = $idEMP;
        Global $GIO;
        $this->DB = $GIO->DB;
    }

    function Ctrlr($P)
    {
        if ($P->Op==='EMP_CFGSet')
            return $this->CFG_Set($P);
        elseif($P->Op === 'EMP_CFGGet')
            return $this->CFG_Get($P);
        elseif($P->Op === 'EMP_CFGGEdit')
            return $this->Edit($P, $P->TipOp);
    }
}
```


al revisar el método Ctrlr, notamos que nuevamente se presenta una estructura de control que utiliza a la sentencia If para direccionar la información. En este caso apreciamos que se está utilizando el tipo de operación como parámetro de comparación, aunque esta información no fue proporcionada por el usuario que registro sus datos en el formulario, los valores necesarios se encontraban en los campos cuyo atributo de tipo fue fijado en `hidden` y se les asigno un valor por defecto.


A continuación, se muestra la estructura de uno de los métodos que utiliza el controlador para acceder al [Modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Modelo) del desarrollo:

```php
function Get($P){
    $Result = $this->DB->Query(<<<SQL
    SELECT *
        FROM EMP_GET($this->idEMP)
    SQL
        );
    return $this->ApplyJSON_Array($Result);
}
```

Como se aprecia en el segmento de código, la consulta a la base de datos se realiza a través de procedimientos almacenados, esto garantiza la integridad de la información manejada e independencia de los componentes (Modelo y Controlador).

