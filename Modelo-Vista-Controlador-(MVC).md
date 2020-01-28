[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Modelo Vista Controlador](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Modelo-Vista-Controlador-%28MVC%29)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

![Esquema MVC](https://miro.medium.com/max/1068/1*stJhKliOuTpX6S2kVuIHNw.png)

El patrón de arquitectura MVC (Modelo Vista Controlador) es un esquema que define la organización independiente del [**Modelo**](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Modelo) (Objetos de Negocio), la [**Vista**](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Vista) (interfaz con el usuario u otro sistema) y el [**Controlador**](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Controlador) (controlador del workflow de la aplicación). 

<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/MVC-Esquema.jpg"  width="300" height="252" align="left" />
Este patrón es uno de los más usados en la actualidad, se puede encontrar tanto en pequeños como en grandes sistemas.
Escucha los sucesos desencadenados por la vista (u otro origen externo) y ejecuta la reacción apropiada a estos sucesos. En la mayoría de los casos, la reacción es llamar a un método del modelo. Puesto que la vista y el modelo están conectados a través de un mecanismo de notificación, el resultado de esta acción se reflejará automáticamente en la vista.

La separación que propone MVC por medio de las distintas capas se puede observar a nivel de diseño, ayudando a los desarrolladores a identificar los componentes de cada capa y la comunicación que existe con los demás componentes.
Al separar la presentación, los datos y la lógica de negocio se tiene una idea más clara de lo que necesita la aplicación, se especifican los componentes y se establecen las relaciones necesarias. La utilización de MVC permite tener menor acoplamiento, modificando sólo las partes involucradas (se modifica solo lo que se necesita), siendo transparente para las demás.
<p align="center">
<img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/MVC-Esquema-Detallado.jpg"/>
</p>

## Conclusiones y/o Recomendaciones ##

En particular se recomienda el uso de este tipo de arquitecturas para el desarrollo de aplicaciones WEB debido a que la aportación más importante de este patrón es la separación de los componentes relacionados a los datos de la aplicación de los componentes de la interfaz de usuario; la separación de las capas permite tener, a nivel de desarrollo, un código más claro, flexible y reusable; al ser un esquema de diseño que que envía comandos al modelo para actualizar su estado y a la vista correspondiente para cambiar su presentación, pero no ser el encargado de manipular los datos ni de generar las salidas se convierte en una pauta interesante en cuanto a seguridad, al llevar al mínimo la probabilidad de corrupción de la información que es un factor importantísimo en la actual era tecnológica.

