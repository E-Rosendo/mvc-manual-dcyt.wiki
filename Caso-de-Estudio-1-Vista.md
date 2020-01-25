[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 1. CobraFacilYa](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-CobraFacilYa) » [Vista](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Vista)


Con la finalidad de mantener coherencia con las ideas expuestas es la descripción del [modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Modelo) para este caso de estudio, se decidió considerar la etapa de registro ya que, la información solicitada en esta forma es registrada en la tabla *tbempresa* de la base de datos.

Para el análisis de la vista usaremos las herramientas de desarrollo de Google Chrome mientras que para su diseño se puede utilizar el editor de código [Visual Studio Code](https://code.visualstudio.com), el cual no es limitativo, ya que para este trabajo se puede utilizar un Entorno de desarrollo integrado( [PHPStorm](https://www.jetbrains.com/es-es/phpstorm/), [WebStorm](https://www.jetbrains.com/es-es/webstorm/)) o Website Builders( [Pinegrow](https://pinegrow.com), [CoffeeCup Free HTML Editor](https://www.coffeecup.com/free-editor/), [Joomla](https://www.joomla.org)) .


A continuación, se muestra los elementos presentes en esta vista del caso de estudio:

<p align="center">
  <img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/code-fragments/Img-1.png">
  <img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/code-fragments/img-2.PNG">
</p>

como se puede apreciar en la imagen, esta vista consiste en un formulario que contiene 9 campos. Para el estudio del código `HTML` correspondiente a la vista de registro, se considerara solo un extracto que nos permita ilustrar  las ventajas del lenguaje de marcado. El extracto que se muestra a continuación considera solo 4 campos del formulario mostrado.


```html

<form action="php/Cntrlr.php" class="was-validated text-body justify-content-center d-flex" data-pg-name="frmEMP_Edit" enctype="multipart/form-data" id="frmEMP_Edit" method="post" name="frmEMP_Edit" role="form" data-toggle="modal">
  <fieldset id="frmEMP_Edit_fieldset">

    <div class="form-group">
        <input data-pg-name="Op" id="Op" name="Op" type="hidden" value="EMP_Edit">
        <input data-pg-name="TipOp" id="TipOp" name="TipOp" type="hidden" value="add">
        <input data-pg-name="idEMP" id="idEMP" name="idEMP" type="hidden" value="">
    </div>

    <div class="container row justify-content-center p-3 ">
      
      <div class="col-12 col-md-8 d-flex justify-content-between">
        <h4 class="text-light bg-primary w-100">Registro de cuenta CobraFacilYA</h4>
        <button class="btn mr-2 ml-2 btn-sm p-1 btn-primary" data-pg-name="btAyuda" data-target="#CFY-A01-Registro" 
           data-toggle="modal" id="btAyuda">?
        </button>
      </div>

     <div class="row justify-content-center col-12 border mb-2 pb-1">
       <div class="alert alert-primary col-8 mb-0 mt-2" role="alert">Información del propietario de la cuenta 
          CobraFacilYA
       </div>
       
       <div class="col-12 col-md-8">
         <label for="Nombre">Nombre</label>
         <input class="form-control" data-pg-name="Nombre" id="Nombre" name="Nombre" placeholder="Su nombre o el de su 
           comercio/empresa" onchange="NombreChange()" required="" type="text">
         <div class="invalid-feedback ">Introduzca su nombre o el de la empresa</div>
       </div>
       
       <div class="col-12 col-md-8">
         <label for="Direccion">Direccion</label>
         <textarea class="form-control" data-pg-name="Direccion" id="Direccion" name="Direccion" placeholder="Indique 
           la ubicación"></textarea>
         <div class="invalid-feedback ">Introduzca su dirección</div>
       </div>
       
       <div class="col-12 col-md-8">
         <label for="Observaciones">Expectativas con CobraFacilYA -
           <i>Opcional</i>
         </label>
         <textarea class="form-control" data-pg-name="Observaciones" id="Observaciones" name="Observaciones" 
           placeholder="Háblenos de sus necesidades y expectativas con CobraFacilYA" rows="3"></textarea>
         <div class="invalid-feedback ">Ofrézcanos información relevante para el servicio a obtener</div>
        </div>

       <div class="row justify-content-center col-12 border mb-2 pb-1">
         <div class="alert alert-primary col-8 mb-0 mt-2" role="alert">
           Datos para contacto / soporte técnico, o para casos de recuperación de la cuenta / pérdida de claves de 
           acceso
         </div>
         <div class="col-12 col-md-8">
           <label for="Email">Email</label>
           <input class="form-control" data-pg-name="Email" id="Email" name="Email" placeholder="Correo electrónico" type="email" required="">
           <div class="invalid-feedback ">
             Introduzca su Email... por este medio podrá recuperar los datos de su cuenta (Login+Password)
           </div>
          </div>
        </div>

      </div>
    </div>
  </fieldset>
</form>

```


Este formulario HTML es el punto principal de interacción entre un usuario y el sitio web, ya que le permite realizar registro de una empresa desde un en un formato adecuado para interactuar. En el codigo HTML anterior resalta la etiqueta `<form>`, a continuacion se muestra nuevamente:

```HTML

<form action="php/Cntrlr.php" class="was-validated text-body justify-content-center d-flex" data-pg-name="frmEMP_Edit" enctype="multipart/form-data" id="frmEMP_Edit" method="post" name="frmEMP_Edit" role="form" data-toggle="modal">

```

En esta etiqueta se presentan varios atributos que definen como se esta comportando este formulario y su relación con el controlador de la aplicación Web. En este caso, el atributo `action` define que la información recolectada en los campos de la vista deben ser procesados por Cntrlr.php y el atributo `method` define que la informacion sera enviada con el método POST.


>Aunque todos sus atributos son opcionales, se considera una buena práctica que siempre al menos los atributos action y method se encuentren presentes.


### El elemento `<form>`

Todos los formularios HTML comienzan con el elemento `<form>` de la siguiente forma:



Este elemento define formalmente un formulario. Es un contenedor como lo son `<div>` o `<p>`, pero también soporta algunos atributos específicos para configurar la forma en que el formulario se comporta. 

* El atributo action define la locación (una URL) desde donde la información recolectada por el formulario debería enviarse.
* El atributo method define con que método HTTP se enviará la información (puede ser "get" o "post"). 

### Elementos `<label>`, `<input>`, y `<textarea>`

Los elementos `<div>` están allí para estructurar nuestro código de forma conveniente y poder darles estilos de una forma más sencilla. Puedes notar el uso de atributo *for* en todos los elementos `<label>`; es la forma correcta de unir un label a un widget en un formulario. Este atributo referencia el id del widget correspondiente. Hay algunos beneficios de hacer esto. El más obvio es permitir al usuario hacer click en el label para activar el widget correspondiente.

```
<label for="Nombre">Nombre</label>
         <input class="form-control" data-pg-name="Nombre" id="Nombre" name="Nombre" placeholder="Su nombre o el de su 
           comercio/empresa" onchange="NombreChange()" required="" type="text">
```

En el elemento `<input>`, el atributo mas importante es *type*. Este atributo es sumamente importante porque define la forma en que el elemento `<input>` se comporta. Puede cambiar radicalmente el elemento. En nuestro ejemplo usamos únicamente el valor text - el valor por defecto de este atributo. Representa un campo de texto básico de una linea que acepta cualquier tipo de texto sin ningún control o validación. 

Por último pero no menos importante, veamos la sintaxis del `<input />` vs. `<textarea></textarea>`. Esta es una de las extrañezas del HTML. La etiqueta `<input>` se cierra a si misma, lo que significa que si quieres cerrar formalmente el elemento, tienes que agregar un " / " al final del mismo y no una etiqueta de cierre. Por el contrario, `<textarea>` no es un elemento que se cierre a si mismo, por lo que tienes que cerrarlo con su etiqueta correspondiente. Esto tiene impacto sobre una característica específica de los formularios HTML: la forma en que defines el valor por defecto.

Ejemplo de etiqueta input:

```html
<input class="form-control" data-pg-name="Email" id="Email" name="Email" placeholder="Correo electrónico" type="email" required="">
```

Ejemplo de etiqueta textarea:

```html
<textarea class="form-control" data-pg-name="Observaciones" id="Observaciones" name="Observaciones" placeholder="Háblenos de sus necesidades y expectativas con CobraFacilYA" rows="3"></textarea>
```

Para definir el valor por defecto de un elemento `<input>` debes usar el atributo *value* de la siguiente forma:

```html
<input type="text" value="by default this element is filled with this text" />
```

Por el contrario, si quieres definir el valor por defecto de un `<textarea>`, solamente tienes que poner el valor por defecto entre el comienzo y el final de las etiquetas del elemento `<textarea>`, así:

```html
<textarea>by default this element is filled with this text</textarea>
```

### El elemento `<button>`
```html
<div class="button">
  <button type="submit">Send your message</button>
</div>
```
Un botón puede ser de tres tipos: `submit`, `reset`, o `button`.

* Un click en un botón *submit* envía la información del formulario a una pagina web definida por defecto en el atributo action del elemento `<form>`.
* Un click en un botón *reset* reinicia inmediatamente todos los widgets del formulario a sus valores por defecto. Desde un punto de viste de UX, esto se considera una mala práctica.
* Un click en un botón *button* no genera acción, pero es muy útil para construir botones customizados con JavaScript.

En el caso de estudio podemos observar la presencia de dos botones en el formulario, al analizar su código html notamos que uno es de tipo *submit* y otro del tipo *button*. A continuación, mostramos su código:

```html
<button class="btn btn-primary ml-3" type="submit">Guardar</button>
```
```html
<button class="btn btn-primary ml-3" data-pg-name="btDiscard" id="btDiscard" type="button">Descartar
</button>
```

Puedes también usar el elemento `<input>` con el *type* correspondiente para producir un botón. La diferencia principal con el elemento `<button>` es que el elemento `<input>` únicamente permite texto plano como su label mientras que el elemento `<button>` permite contenido HTML en su label.


### Formulario Lleno
<p align="center">
   <img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/code-fragments/Img-3.png">
</p>