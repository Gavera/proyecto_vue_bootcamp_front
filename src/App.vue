<template>
  <div>
   
    <ul v-if="listaUsuarios.length > 0">
      <li v-for="usuario in listaUsuarios" :key="nombreUsuario">
        {{ "nombre : " + usuario.name + "tiene " + usuario.age }}
      </li>
    </ul>

     <p v-if="listaUsuarios.length === 0" >la lista está vacia</p>

    <h1>formulario de usuarios</h1>
    <form @submit.prevent="agregarUsuario">
        <label>Nombre</label>
        <input v-model="nombreUsuario" type="text" name="nombre" >
        <label>edad</label>
        <input v-model="edadUsuario" type="number" name="edad" >
        <button type="submit"> guardar Usuario </button>
    </form>

    <div v-bind="todosLosAtributos">CONTENEDOR GRANDE</div>
   
  </div>
</template>


<style scoped>

h1{
  color:red;
}

</style>


<script>
export default {
  // data must be a function in components
  data() {
    return {
      message: {
        name: "emilio",
        age: 20,
      },
      listaUsuarios: [{
        nombreUsuario: "angelina",
        edad:10
      }],
      nombreUsuario: "",
      edadUsuario: 0,
      todosLosAtributos:{
        style:{
          color:"red",
        }
      }
    };
  },
  methods: {
    agregarUsuario(){

      this.listaUsuarios.push({name: this.nombreUsuario , age:this.edadUsuario})

      this.todosLosAtributos = {
        style:{
          color:"yellow",
          fontSize: "30px",
        }
      }
    }
  }

  
};
</script>
