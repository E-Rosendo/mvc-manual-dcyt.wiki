[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Modelo Vista Controlador(MVC)](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Modelo-Vista-Controlador-%28MVC%29) » [Controlador](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Controlador)

Este se encarga de gestionar las instrucciones que se reciben, atenderlas y procesarlas. Por medio de él se comunican el modelo y la vista: solicitando los datos necesarios; manipulándolos para obtener los resultados; y entregándolos a la vista para que pueda mostrarlos.

Para tener una ejecución de los eventos correctamente, se creará el controlador y será el intermediario entre el [**modelo**](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Modelo) y la [**vista**](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Vista).

```php
public class InternController {
    private Intern model;
    private InternView view;
 
    public InternController(Intern model, InternView view){
       this.model = model;
       this.view = view;
    }
 
    public String getInternName() {
        return model.getName();	
     }
     
     public void setInternName(String name){
        model.setName(name);		
     }
  
     public String getInternLastname() {
        return model.getLastname();
     }
     
     public void setInternLastname(String lastname) {
        model.setLastname(lastname);	
     }
     
     public void updateView(){				  
       view.printInternDetails(model.getName(), model.getLastname());
    }	
 }
```
