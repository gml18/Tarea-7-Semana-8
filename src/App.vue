<template>
  <div class="container">
    <h1>Registrar Persona</h1>
    <form @submit.prevent="crearPersona">
      <div>
        <label>Nombre:</label>
        <input v-model="nombre" required />
      </div>
      <div>
        <label>Edad:</label>
        <input type="number" v-model="edad" required />
      </div>
      <div>
        <label>Email:</label>
        <input type="email" v-model="email" required />
      </div>
      <button type="submit">Guardar</button>
    </form>

    <p v-if="mensaje">{{ mensaje }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const nombre = ref('')
const edad = ref('')
const email = ref('')
const mensaje = ref('')

const crearPersona = async () => {
  try {
    const response = await axios.post('http://localhost:3000/api/personas', {
      nombre: nombre.value,
      edad: edad.value,
      correo: email.value
    })
    mensaje.value = '✅ Persona creada correctamente'
    nombre.value = ''
    edad.value = ''
    email.value = ''
  } catch (error) {
    console.error(error)
    mensaje.value = '❌ Error al crear persona'
  }
}
</script>

<style>
body {
  background: #121212;
  color: #fff; /* Esto hace que todo el texto sea blanco */
  font-family: Arial, sans-serif;
}

.container {
  max-width: 480px;
  margin: 30px auto;
  padding: 20px;
  border: 1px solid #333;
  border-radius: 10px;
  background: #1e1e1e;
}

input, button {
  display: block;
  margin-top: 5px;
  margin-bottom: 15px;
  width: 100%;
  padding: 8px;
  background: #2a2a2a;
  border: 1px solid #444;
  color: white;
}

button {
  background: #42b983;
  color: white;
  border: none;
  cursor: pointer;
}
button:hover {
  background: #369870;
}
</style>