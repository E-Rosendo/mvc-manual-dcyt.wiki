[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 2. SIMS](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-2) » [Vista](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-2-Vista)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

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

## Pantalla de Transacciones Comerciales

A continuación se presentan la pantalla que lista las transacciones comerciales.

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/TransactionViewAfter.jpeg">

```html
<main>
  <div class="container">
    <center>
      <h2>Transaction Details</h2>
    </center>
    <div class="section"></div>
    <table>
      <thead>
        <tr>
          <th>Customer Name</th>
          <th>Quantity</th>
          <th>Measurment</th>
          <th>Price</th>
          <th>Supplier</th>
	  <th></th>
	</tr>
      </thead>
      <tbody>	
        <tr>
	  <td>ABASTO IMPERIAL</td>
	  <td>17</td>
          <td>KG</td>
	  <td>1547000</td>
	  <td>Polar</td>
	  <td>
	    <form method="POST">
	      <input type="hidden" name="csrfmiddlewaretoken" 
               value="F9BWmGcoJgeGRF72lXKL9pVlRJLXuNl47k5n3IH7c2woRFFRPdQ7XDqvmYlgPYXa">
	      <input type="hidden" name="tiddel" value="24">
	      <button type="submit" class="btn indigo">
		DELETE
	      </button>
	    </form>
	  </td>
	</tr>
	<tr>
          <td>HIPERLIDER</td>
	  <td>30</td>
          <td>KG</td>
	  <td>2730000</td>
	  <td>Polar</td>
	  <td>
	    <form method="POST">
	      <input type="hidden" name="csrfmiddlewaretoken" 
               value="F9BWmGcoJgeGRF72lXKL9pVlRJLXuNl47k5n3IH7c2woRFFRPdQ7XDqvmYlgPYXa">
	      <input type="hidden" name="tiddel" value="23">
	      <button type="submit" class="btn indigo">
		DELETE
	      </button>
	     </form>
	    </td>
          </tr>
	  <tr>
	    <td>CENTRAL MADEIRENSE</td>
	    <td>15</td>
	    <td>KG</td>
	    <td>1365000</td>
	    <td>Polar</td>
	    <td>
	      <form method="POST">
	        <input type="hidden" name="csrfmiddlewaretoken" 
                value="F9BWmGcoJgeGRF72lXKL9pVlRJLXuNl47k5n3IH7c2woRFFRPdQ7XDqvmYlgPYXa">
		<input type="hidden" name="tiddel" value="22">
		<button type="submit" class="btn indigo">
		   DELETE
		</button>
	    </form>
	  </td>
	</tr>
      </tbody>
    </table>
  </div>
</main>
```html

