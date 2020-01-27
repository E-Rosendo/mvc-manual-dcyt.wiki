[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 3. TaskList](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-3) » [Controlador](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-3-Controlador)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &emsp;   &nbsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

Continuando con el análisis del apartado de lista de tareas del caso de estudio, analizaremos el código presente en el archivo routes.php ya que la información solicitada en la vista se envía en primer lugar a este archivo para luego ser procesada correctamente por el metodo del controlador que corresponda según lo especificado en este archivo. A continuación, se muestra un extracto del código presente en este archivo:

```php

Route::view('/', 'welcome');

Auth::routes();

Route::get('/home', 'HomeController@index')
    ->name('home');

Route::get('/admin', 'AdminController@admin')
    ->middleware('is_admin')
    ->name('admin');

```

En el segmento de código anterior se aprecia que existen 2 rutas cuyo método `HTTP` para acceso es `GET`, una de estas rutas corresponde a la pantalla para el inicio de sesión (`/admin`) y la otra corresponde a la pantalla principal en donde se listan las tareas (`/home`), el método `GET` en ambos casos toma 2 parámetros de entrada, el segundo corresponde al nombre del controlador y del método que manejara la solicitud.

Ya que este caso de estudio se centra en la lista de tareas, revisaremos el código presente en el controlador `TaskController`, ya que los métodos invocados por el codigo `JS` presente en la vista envia las solicitudes a una ruta relacionada con este controlador:

```php
class TaskController extends Controller
{
 public function index()
   {
       return $this->model->all();
   }

   public function store(Request $request)
   {
       $this->validate($request, [
           'body' => 'required|max:500'
       ]);

       // create record and pass in only fields that are fillable
       return $this->model->create($request->only($this->model->getModel()->fillable));
   }

   public function show($id)
   {
       return $this->model->show($id);
   }

   public function update(Request $request, $id)
   {
       // update model and only pass in the fillable fields
       $this->model->update($request->only($this->model->getModel()->fillable), $id);

       return $this->model->find($id);
   }

   public function destroy($id)
   {
       return $this->model->delete($id);
   }

}
```

Podremos observar que en el archivo se encuentra declarada la clase TaskController y esta compuesta por 5 metodos, de los cuales 3 son invocados por los métodos asociados a botones de la vista, el método `index`, `store` y `delete` están asociados a los metodos `fetchTaskList`,`createTask`, `deleteTask`.

Estos metodos acceden a la base de datos mediante el enlace que existe entre el modelo `model` y la entidad `task`, ademas de los metodos que el modelo proporciona.

 