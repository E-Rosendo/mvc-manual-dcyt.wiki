[Home](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki) » [Casos de Estudio](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Casos-de-Estudio) » [Caso 3. TaskList](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-3) » [Vista](https://github.com/E-Rosendo/mvc-manual-dcyt/wiki/Caso-de-Estudio-3-Vista)
<span style="float: right">
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &emsp; &emsp; &emsp; &emsp; &emsp;   &nbsp; <a href=https://mvc-wikia.herokuapp.com>Navegar al mapa del sitio</a>
</span>

Con la finalidad de mantener coherencia con las ideas expuestas es la descripción del modelo para este caso de estudio, se decidió considerar el registro de tareas, la información registrada en esta lista es guardada en la tabla **tasks** de la base de datos.


Para el análisis de la vista usaremos las herramientas de desarrollo de Google Chrome mientras que para su diseño se puede utilizar el editor de código [Visual Studio Code](https://code.visualstudio.com), el cual no es limitativo, ya que para este trabajo se puede utilizar un Entorno de desarrollo integrado( [PHPStorm](https://www.jetbrains.com/es-es/phpstorm/), [WebStorm](https://www.jetbrains.com/es-es/webstorm/)) o Website Builders( [Pinegrow](https://pinegrow.com), [CoffeeCup Free HTML Editor](https://www.coffeecup.com/free-editor/), [Joomla](https://www.joomla.org)) .

A continuación, se muestra los elementos presentes en esta vista del caso de estudio:

<p align="center">
  <img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/TaskListEmpty.JPG">
</p>

como se puede apreciar en la imagen, esta vista consiste en un campo de texto con un botón para insertar tareas y una lista para mostrarlas. Para el estudio del código HTML correspondiente a la vista, se considerara solo un extracto que nos permita ilustrar las ventajas del lenguaje de marcado.

```html
<div class='row'>
  <h1>My Tasks</h1>
  <h4>New Task</h4>
  <form action="#" @submit.prevent="createTask()">
    <div class="input-group">
      <input v-model="task.body" type="text" name="body" class="form-control" autofocus>
      <span class="input-group-btn">
        <button type="submit" class="btn btn-primary">New Task</button>
      </span>
     </div>
  </form>
  <h4>All Tasks</h4>
    <div class="row text-center" v-if="loading">
      <rotate-square2></rotate-square2>
    </div>

   <ul class="list-group" v-if="!loading">
     <li v-if='list.length === 0'>There are no tasks yet!</li>
     <li class="list-group-item" v-for="(task, index) in list">

        {{ task.body }}

        <button @click="deleteTask(task.id)" class="btn btn-danger btn-xs pull-right">Delete</button>
      </li>
   </ul>
</div>
```

ademas del código `HMTL`, se ha añadido código javascript para ampliar la funcionalidad de la vista, a continuación se anexa este código: 

```javascript
<script>
  import {RotateSquare2} from 'vue-loading-spinner';

  export default {
  components: {
    RotateSquare2
  },
  
  data() {
    return {
      loading: true,
      list: [],
      task: {
        id: '',
        body: ''
        }
      };
    },
        
   created() {
     this.fetchTaskList();
   },
        
   methods: {
   fetchTaskList() {
     axios.get('api/tasks')
     .then((res) => {
       this.list = res.data;
       this.loading = false;
      })
      .catch((err) => console.error(err));;
   },
 
   createTask() {
     axios.post('api/tasks', this.task)
     .then((res) => {
       this.task.body = '';
     })
     .catch((err) => console.error(err));
   },
 
   deleteTask(id) {
     axios.delete('api/tasks/' + id)
     .then((res) => {
            this.fetchTaskList()
          })
          .catch((err) => console.error(err));
        },
      }
    }
  </script>
</script>

```

se puede apreciar en el código que se esta haciendo uso de Axios, una librería para `JS` que permite realizar solicitudes `HTTP`, en este extracto de código se nota la creación de 3 métodos: `fetchTaskList`,`createTask`, `deleteTask`.

En el codigo `HMTL` se puede observar como el formulario está relacionados al método `createTask`  y uno de los botones esta relacionado al método `deleteTask`. A continuación, se resaltan estos segmentos de código:

```html
<form action="#" @submit.prevent="createTask()">
  <div class="input-group">
    <input v-model="task.body" type="text" name="body" class="form-control" autofocus>
    <span class="input-group-btn">
      <button type="submit" class="btn btn-primary">New Task</button>
    </span>
  </div>
</form>
```

``` html
<button @click="deleteTask(task.id)" class="btn btn-danger btn-xs pull-right">Delete</button>
```

Ahora, se muestra la lista de tareas luego de crear un registro.
 
<p align="center">
  <img src="https://github.com/E-Rosendo/mvc-manual-dcyt/blob/master/Resources/TaskList.JPG">
</p>




