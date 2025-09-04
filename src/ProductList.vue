<script setup>
    import {ref, computed} from 'vue';

    //1 busqueda
    const search = ref('')
    // 2 lista local
    const products = ref([
        {id: 1, nombre: 'Teclado Mecanico', precio: 45000, stock: 3},
        {id: 2, nombre: 'Mouse', precio: 20000, stock: 0},
        {id: 3, nombre: 'Monitor', precio: 150000, stock: 5},
        {id: 4, nombre: 'Mouse Pad', precio: 12000, stock: 2},
    ])

    // 3 emitir

    const emit = defineEmits(['agregar'])

    // 4 filtrar

    const query = computed(() => search.value.trim().toLowerCase())

    // 5 productos filtrados

    const filter = computed (() => {
        if (!query.value) return products.value
        return products.value.filter(p =>
            p.nombre.toLowerCase().includes(query.value)
        )
    })

    // 6 boton

    function add (p) {
        if (p.stock == 0) return
        emit('agregar', { id: p.id, nombre: p.nombre, precio: p.precio })

        p.stock--
    }

</script>

<template>

    <section class="wrap">

        <input
            v-model.trim="search"
            type = "text"
            placeholder="Buscar por nombre"
            class = "search"
        />
        
        <p v-if="filter.length === 0" class="empty">
            No hay productos que coincidan con "{{ search }}"
        </p>

        <!--Listado-->
        <ul v-else class="grid">
            <li v-for = "p in filter" :key="p.id" class="item">
                <header class ="row">
                    <h3 class = "name">{{ p.nombre }}</h3>
                    <span class = "price">$ {{ p.precio.toLocaleString('es-AR') }}</span>
                </header>
                <p class="stock" :class="{ out: p.stock === 0 }">
                    {{ p.stock === 0 ? 'Sin stock' : `Stock: ${p.stock}` }}
                </p>

                    <button
                        class="add"
                        :disabled="p.stock === 0"
                        @click="add(p)"
                    >
                        Agregar al carrito
                    </button>

            </li>
        </ul>

    </section>

</template>

<style scoped>
.wrap { display: grid; gap: 1rem; max-width: 720px; padding: 1rem; }
.search { padding: .6rem .75rem; border: 1px solid #d1d5db; border-radius: .5rem; outline: none; }
.search:focus { border-color: #6366f1; box-shadow: 0 0 0 3px #eef2ff; }

.empty { padding: .75rem; border: 1px dashed #d1d5db; border-radius: .5rem; color: #6b7280; }

.grid { display: grid; gap: .75rem; }
.item { border: 1px solid #e5e7eb; border-radius: .75rem; padding: .75rem; background: #fff; display: grid; gap: .5rem; }
.row { display: flex; justify-content: space-between; align-items: center; }
.name { margin: 0; font-size: 1.05rem; }
.price { font-weight: 600; }

.stock { font-size: .9rem; color: #065f46; }
.stock.out { color: #991b1b; }

.add { padding: .5rem .8rem; border: 0; border-radius: .5rem; background: #0ea5e9; color: white; font-weight: 600; cursor: pointer; }
.add:disabled { background: #bae6fd; cursor: not-allowed; }
</style>


