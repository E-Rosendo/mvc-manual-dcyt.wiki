[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 1. CobraFacilYa](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-CobraFacilYa) » [Controlador](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Controlador)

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
        elseif($P->Op ===)
            return $this->Edit($P, $P->TipOp);
    }
}
```


