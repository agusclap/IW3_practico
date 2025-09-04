<script setup>
import { ref , computed} from 'vue'
import Register from './Register.vue'
import ProductList from './ProductList.vue' // <-- nuevo

const lastUser = ref('')

function onRegister(user){
  lastUser.value = user
  console.log('Usuario registrado en App.vue', user)
}

// carrito mínimo para testear el evento
const cart = ref([]) // [{ id, nombre, precio, qty }]

function handleAdd(product) {
  const item = cart.value.find(i => i.id === product.id)
  if (item) item.qty++
  else cart.value.push({ ...product, qty: 1 })
}

const totalItems = computed(() =>
  cart.value.reduce((acc, it) => acc + it.qty, 0)
)
const totalPrice = computed(() =>
  cart.value.reduce((acc, it) => acc + it.qty * it.precio, 0)
)
</script>

<template>
  <main style="padding:1rem;font-family: system-ui;">
    <h1>Registro de Clientes</h1>

    <!-- Tu tarea anterior, intacta -->
    <Register @register="onRegister" />
    <p v-if="lastUser" style="margin-top:1rem; border:1px solid #a7f3d0; padding:.5rem; border-radius:.5rem;">
      Último usuario registrado: {{ lastUser }}
    </p>

    <hr style="margin:1.5rem 0;" />

    <!-- Nueva tarea: listado con búsqueda -->
    <ProductList @agregar="handleAdd" />

    <section style="margin-top:1.25rem;">
      <h2>Carrito ({{ totalItems }})</h2>
      <ul v-if="cart.length">
        <li v-for="it in cart" :key="it.id">
          {{ it.nombre }} × {{ it.qty }} — $ {{ (it.qty * it.precio).toLocaleString('es-AR') }}
        </li>
      </ul>
      <p v-else style="color:#6b7280;">Tu carrito está vacío.</p>

      <p v-if="cart.length" style="margin-top:.5rem;font-weight:600;">
        Total: $ {{ totalPrice.toLocaleString('es-AR') }}
      </p>
    </section>
    
  </main>
</template>
