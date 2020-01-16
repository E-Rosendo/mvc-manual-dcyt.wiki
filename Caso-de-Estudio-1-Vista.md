# Vista

Con la finalidad de mantener coherencia con las ideas expuestas es la descripción del [modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Modelo) para este caso de estudio, se decidió considerar la etapa de registro ya que, la información solicitada en esta forma es registrada en la tabla *tbempresa* de la base de datos.

Para el análisis de la vista usaremos las herramientas de desarrollo de Google Chrome mientras que para su diseño se puede utilizar el editor de código [Visual Studio Code](https://code.visualstudio.com), el cual no es limitativo, ya que para este trabajo se puede utilizar cualquier editor de código( [Sublime Text](https://www.sublimetext.com), [Atom](https://atom.io), [Notepad++](https://notepad-plus-plus.org)), Entorno de desarrollo integrado( [PHPStorm](https://www.jetbrains.com/es-es/phpstorm/), [WebStorm](https://www.jetbrains.com/es-es/webstorm/)) o Website Builders( [Pinegrow](https://pinegrow.com), [CoffeeCup Free HTML Editor](https://www.coffeecup.com/free-editor/), [Joomla](https://www.joomla.org)) .


A continuación, se muestra los elementos presentes en esta vista del caso de estudio:

<p align="center">
  <img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/code-fragments/Img-1.png">
  <img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/code-fragments/img-2.PNG">
</p>

El código `HTML` correspondiente a la vista de registro es el siguiente:


```html

<form action="php/Cntrlr.php" class="was-validated text-body justify-content-center d-flex" data-pg-name="frmEMP_Edit" enctype="multipart/form-data" id="frmEMP_Edit" method="post" name="frmEMP_Edit" role="form" data-toggle="modal">
  <fieldset id="frmEMP_Edit_fieldset">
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
      </div>
    </div>
  </fieldset>
</form>

```

como se puede apreciar en la imagen esta vista consiste en un formulario que contiene 9 campos. Explicaremos su estructura a continuacion:


## Formularios HTML

Los formularios HTML son uno de los puntos principales de interacción entre un usuario y un sitio web o aplicación. Ellos permiten a los usuarios enviar información a un sitio web. La mayor parte de las veces se envía información a un servidor web, pero la página web también puede interceptarla para usarla por su lado.

Un formulario HTML está hecho de uno o más widgets. Estos widgets pueden ser campos de texto (de una linea o multilínea), cajas de selección, botones, checkboxes, o botones de radio. La mayoría del tiempo, estos widgets están junto a un label que describe su propósito.

### El elemento `<form>`

Todos los formularios HTML comienzan con el elemento `<form>` de la siguiente forma:

```HTML
<form action="/my-handling-form-page" method="post">

</form>
```

Este elemento define formalmente un formulario. Es un contenedor como lo son `<div>` o `<p>`, pero también soporta algunos atributos específicos para configurar la forma en que el formulario se comporta. Todos sus atributos son opcionales pero se considera una buena práctica que siempre al menos el los atributos action y method se encuentren presentes.

* El atributo action define la locación (una URL) desde donde la información recolectada por el formulario debería enviarse.
* El atributo method define con que método HTTP se enviará la información (puede ser "get" o "post"). 

### Formulario Lleno
<p align="center">
   <img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/code-fragments/Img-3.png">
</p>