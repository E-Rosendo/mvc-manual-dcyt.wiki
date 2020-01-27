[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 2. SIMS](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-2) » [Controlador](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-2-Controlador)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &nbsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

Continuando con el análisis del apartado de inventario del caso de estudio, analizaremos el código presente en el archivo view.py ya que la información presente en la vista es procesada por este archivo. A continuación, se muestra un extracto del código presente en este archivo:

```python
def inventory(request):
    inventory = Inventory.objects.all().order_by('id')
    total_products = Inventory.objects.all().count()
    total_value = [i.quantity * i.selling_price for i in inventory]
    context = {
        'inventory': inventory,
        'total_products': total_products,
        'total_value': sum(total_value),
    }
    return render(request, 'home/index.html', context)
```

Como se puede apreciar en el código, el controlador esta enviando a la vista un arreglo llamado **context**, cuyo contenido incluye la información de los productor, el numero total de elementos en inventario y la suma del valor de estos elementos.

la consulta a la base de datos para obtener la información de los artículos en inventario se realiza utilizando el modelo Inventory, con ayuda del método **all()** cuyo retorno es un arreglo con todos los elementos de la entidad, luego  a este arreglo se le aplica un filtro para ordenar los elementos utilizando su *id*. A continuación se resalta la linea de código:

```
  inventory = Inventory.objects.all().order_by('id')
```

el calculo del total de productos se realiza utilizando el método **count()** del modelo mientras que el calculo del valor de los productos se hace utilizando comprensión de listas propias de python.

```python
    total_products = Inventory.objects.all().count() # conteo de los elementos en inventario
    total_value = [i.quantity * i.selling_price for i in inventory] # calculo del valor total de los elementos
```

Finalmente, todo estos datos son enviados a la vista utilizando el método **render()**, este método se encarga de enviar el arreglo **context** a la vista correspondiente para cargar dinamicamente los datos.