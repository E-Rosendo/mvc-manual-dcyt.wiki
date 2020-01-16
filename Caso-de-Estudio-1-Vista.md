# Vista

Con la finalidad de mantener coherencia con las ideas expuestas es la descripción del [modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-1-Modelo) para este caso de estudio, se decidió considerar la etapa de registro ya que, la información solicitada en esta forma es registrada en la tabla *tbempresa* de la base de datos.

Para el análisis de la vista usaremos las herramientas de desarrollo de Google Chrome mientras que para su diseño se puede utilizar el editor de código [Visual Studio Code](https://code.visualstudio.com), el cual no es limitativo, ya que para este trabajo se puede utilizar cualquier editor de código( [Sublime Text](https://www.sublimetext.com), [Atom](https://atom.io), [Notepad++](https://notepad-plus-plus.org)), Entorno de desarrollo integrado( [PHPStorm](https://www.jetbrains.com/es-es/phpstorm/), [WebStorm](https://www.jetbrains.com/es-es/webstorm/)) o Website Builders( [Pinegrow](https://pinegrow.com), [CoffeeCup Free HTML Editor](https://www.coffeecup.com/free-editor/), [Joomla](https://www.joomla.org)) .


A continuacion, se muestra los elementos presentes en esta vista del caso de estudio:


<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/code-fragments/Img-1.png">
<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/code-fragments/img-2.PNG">


El codigo HTML correspondiente a la vista de registro es el siguiente:


```html

<form action="php/Cntrlr.php" class="was-validated text-body justify-content-center d-flex" data-pg-name="frmEMP_Edit" enctype="multipart/form-data" id="frmEMP_Edit" method="post" name="frmEMP_Edit" role="form" data-toggle="modal">
  <fieldset id="frmEMP_Edit_fieldset">

  </fieldset>
</form>

```
## Formularios HTML

Los formularios HTML son uno de los puntos principales de interacción entre un usuario y un sitio web o aplicación. Ellos permiten a los usuarios enviar información a un sitio web. La mayor parte de las veces se envía información a un servidor web, pero la página web también puede interceptarla para usarla por su lado.

Un formulario HTML está hecho de uno o más widgets. Estos widgets pueden ser campos de texto (de una linea o multilínea), cajas de selección, botones, checkboxes, o botones de radio. La mayoría del tiempo, estos widgets están junto a un label que describe su propósito.


### Formulario Lleno

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/code-fragments/Img-3.png">

El codigo `HTML` asociado a dicha vista se puede observar a continuación:
