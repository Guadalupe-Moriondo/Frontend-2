<template>
  <div class="container">
    <div class="login-layout">
      
      <div v-if="message" class="message">{{ message }}</div>

      <h2 class="welcome">Crear usuario</h2>

      <form class="login-container" @submit.prevent="handleCreate">
        <input v-model="newUser.nombre" placeholder="Nombre" required />
        <input v-model="newUser.email" placeholder="Email" required />
        <input v-model="newUser.password" type="password" placeholder="Contraseña" required />
        <select v-model="newUser.rol">
          <option value="cliente">Cliente</option>
          <option value="vendedor">Vendedor</option>
          <option value="repartidor">Repartidor</option>
        </select>
        <button class="action-btn" type="submit">Guardar</button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { getUsers, createUser, updateUser, deleteUser } from '../services/usersService.js'

const users = ref([])

const newUser = ref({
  nombre: '',
  email: '',
  password: '',
  rol: 'cliente',
})

const editingUser = ref(null)

const message = ref('')
const messageType = ref('')

const showMessage = (text, type = 'success') => {
  message.value = text
  messageType.value = type
  setTimeout(() => {
    message.value = ''
  }, 3000)
}

// Cargar usuarios
const loadUsers = async () => {
  try {
    users.value = await getUsers()
  } catch (error) {
    showMessage('Error cargando usuarios', 'error')
  }
}

onMounted(loadUsers)

// Crear usuario
const handleCreate = async () => {
  try {
    await createUser(newUser.value)
    newUser.value = { nombre: '', email: '', password: '', rol: 'cliente' }
    showMessage('Usuario creado correctamente', 'success')
    loadUsers()
  } catch (error) {
    showMessage('Error al crear usuario', 'error')
  }
}

// Editar usuario
const editUser = (user) => {
  editingUser.value = { ...user } // Copia superficial
}

// Cancelar edición
const cancelEdit = () => {
  editingUser.value = null
}

// Actualizar usuario
const handleUpdate = async () => {
  try {
    const dataToSend = { ...editingUser.value }
    if (!dataToSend.password) delete dataToSend.password
    await updateUser(dataToSend.id, dataToSend)
    editingUser.value = null
    showMessage('Usuario actualizado correctamente', 'success')
    loadUsers()
  } catch (error) {
    showMessage('Error al actualizar usuario', 'error')
  }
}
</script>
