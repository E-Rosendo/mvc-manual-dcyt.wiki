# Vista

En la siguiente pantalla se pueden observar la vistas correspondientes a las diversas pantallas desplegadas dentro de el site de demostración para este caso de estudio.

## Apartado de Inventario

A continuación se presenta la pantalla del apartado de inventario del sitio.

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/InventoryViewBefore.jpeg">

El codigo `HTML` asociado a dicha vista se puede observar a continuación:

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