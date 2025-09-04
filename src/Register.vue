
<script setup>
    import { ref } from 'vue'
    const name = ref('')

    const emit = defineEmits(['register'])

    function register(){
        const user = name.value.trim()
        if(!user) return
        
        console.log('Registrando usuario', user)

        emit('register', user)

        name.value = ''
    }
</script>

<template>
    <div>
        Registro de clientes
        <input 
            v-model.trim="name" 
            placeholder = "Nombre"
            @keyup.enter="register"
        />
        <button :disabled="!name" @click="register">Registrar</button>
    </div>
</template>

<style scoped>

</style>