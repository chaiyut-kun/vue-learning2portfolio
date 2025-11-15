<script setup>
import { reactive, ref, watch, watchEffect,  } from 'vue';

const formData = reactive({
    firstname: '',
    lastname: ''
})

const fullname = ref('')

// watch(
//     () => [formData.firstname, formData.lastname], (newName, oldName) => {
//     fullname.value = `${newName[0]} ${newName[1]}`
// })

watchEffect(() => {
    fullname.value = `${formData.firstname} ${formData.lastname}`
})


</script>

<template>
    <div>
        <div>Fullname: {{ fullname }}</div>
        <input type="text" v-model="formData.firstname">
        <input type="text" v-model="formData.lastname">
    </div>
</template>