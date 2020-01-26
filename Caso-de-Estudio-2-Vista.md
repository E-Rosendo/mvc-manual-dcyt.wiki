[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 2. SIMS](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-2) » [Vista](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-2-Vista)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

A continuación, se pueden observar la vistas correspondientes a las diversas pantallas desplegadas dentro de el site de demostración para este caso de estudio.

## Apartado de Inventario

Con la finalidad de mantener coherencia con las ideas expuestas es la descripción del [modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-2-Modelo) para este caso de estudio, se decidió considerar la creación de transacciones ya que, la información solicitada en esta forma es registrada en la tabla **home_inventory**, **home_transaction** y **home_transaction_line_detail** de la base de datos.

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/InventoryViewBefore.jpeg">

como se puede apreciar en la imagen, esta vista consiste en una tabla que permite visualizar los datos de cada uno de los productos en inventario. Para el estudio del código HTML correspondiente a la vista, se considerara solo un extracto que nos permita ilustrar las ventajas del lenguaje de marcado.

```html
<main>
  <div class="container">
    <center>
       <h2>Inventory Details</h2>
    </center>
  <div>
    <h4>Total Inventory Value : 12103000</h4>
    <h4>Total Products : 1</h4>
  </div>
  <div class="section"></div>
  <table class="responsive-table highlight">
    <thead>
      <tr>
        <th>#</th>
        <th>Product Name</th>
        <th>Quantity</th>
        <th>Measurement</th>
        <th>Orignal Price</th>
        <th>Profit</th>
        <th>Selling Price</th>
        <th>Supplier</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>12</td>
        <td>HARINA PAN</td>
        <td>133</td>
        <td>KG</td>
        <td>70000</td>
        <td>30</td>
        <td>91000</td>
        <td>Polar</td>
      </tr>				
     </tbody>
    </table>
  </div>
</main>
```

Aunque se muestra una lista de elementos estática, realmente se esta utilizando el motor de plantillas de **Django** para cargar los datos presentes en la base de dato, ya que proporciona un potente mini-lenguaje para definir la capa de su aplicación orientada al usuario, fomentando una separación limpia de la aplicación y la lógica de presentación. A continuación se muestra el extracto de código:

```html
<div class="section"></div>
  <table class="responsive-table highlight">
  <thead>
    <tr>
      <th>#</th>
      <th>Product Name</th>
      <th>Quantity</th>
      <th>Measurement</th>
      <th>Orignal Price</th>
      <th>Profit</th>
      <th>Selling Price</th>
      <th>Supplier</th>
    </tr>
  </thead>
  <tbody>
    {% for i in inventory %}
    <tr>
      <td>{{i.id}}</td>
      <td>{{i.pname}}</td>
      <td>{{i.quantity}}</td>
      <td>{{i.measurement}}</td>
      <td>{{i.orginal_price}}</td>
      <td>{{i.profit}}</td>
      <td>{{i.selling_price}}</td>
      <td>{{i.supplier}}</td>
    </tr>
    {% endfor %}
  </tbody>
  </table>	
</div>
```

se aprecia como el mini-lenguaje de **Django** permite combinar estructuras de control con el codigo `HTML` permitiendo la creación de paginas dinámicas con mayor facilidad.  
