[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Modelo Vista Controlador(MVC)](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Modelo-Vista-Controlador-%28MVC%29) » [Modelo](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Modelo)


Este componente se encarga de manipular, gestionar y actualizar los datos. Si se utiliza una base de datos aquí es donde se realizan las consultas, búsquedas, filtros y actualizaciones.


* El modelo contiene únicamente los datos puros de la aplicación; no contiene lógica que describe cómo pueden presentarse los datos a un usuario.
* Contiene el núcleo de la funcionalidad (dominio) de la aplicación.
* Encapsula el estado de la aplicación.
* No sabe nada / independiente del Controlador y la Vista.
* Comúnmente se encarga de comunicarse con la base de datos mediante funciones que accederán a las tablas y realizará las funciones habituales de datos.


A continuación, se presenta la descripción de un modelo el cual se llamará “Intern” y nos ayudará a describir las características propias del objeto.


```java
public class Intern {
   private String name;
   private String lastname;
   private String city;
   private String phone;
   
   public String getName() {
      return name;
   }
   
   public void setName(String name) {
      this.name = name;
   }

   public String getLastname() {
      return lastname;
   }
   
   public void setLastname(String lastname) {
      this.lastname = lastname;
   }
}
```
