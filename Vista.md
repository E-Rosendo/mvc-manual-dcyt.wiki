[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Modelo Vista Controlador(MVC)](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Modelo-Vista-Controlador-%28MVC%29) » [Vista](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Vista)

Este componente se encarga de mostrarle al usuario final las pantallas, ventanas, páginas y formularios; el resultado de una solicitud. Desde la perspectiva del programador este componente es el que se encarga del frontend; la programación de la interfaz de usuario si se trata de una aplicación de escritorio, o bien, la visualización de las páginas web (CSS, HTML, HTML5 y JavaScript).

* Es la presentación del Modelo.
* Puede acceder al Modelo, pero nunca cambiar su estado.
* Puede ser notificada cuando hay un cambio de estado en el Modelo.
* La vista sabe cómo acceder a los datos del modelo, pero no sabe el significado de estos datos ni lo que el usuario puede hacer para manipularlos.
* Se trata del código que nos permitirá presentar los datos que el modelo nos proporciona, como ejemplo podríamos decir que en una aplicación web es el código HTML que nos permite mostrar la salida de los datos procesados.


Se creará la vista para mostrar los resultados del ejemplo iniciado en el apartado relativo al [**modelo**](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Modelo), en este caso, se utilizará imprimir en consola.


```java
public class InternView {
    public void printInternDetails(String internName, String internLastname){
       System.out.println("Intern: ");
       System.out.println("Name: " + internName);
       System.out.println("Lastname: " + internLastname);
    }
 }
```
