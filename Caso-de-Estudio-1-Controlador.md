# Controlador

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