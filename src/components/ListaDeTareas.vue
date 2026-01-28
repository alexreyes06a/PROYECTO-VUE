<template>
    <div>
        <h2>LISTA DE TAREAS</h2>
        <input type="text" v-model="NUEVATAREA" @keyup.enter="addTarea">
        <ul>
            <li v-for="(TAREA,index) in TAREAS" :key="index">
                {{ TAREA }}
            </li>
        </ul>
    </div>
</template>

<script setup>
import { ref } from 'vue';
const TAREAS = ref([])
const NUEVATAREA = ref('')
const addTarea = ()=>{
    TAREAS.value.push(NUEVATAREA.value);
    NUEVATAREA.value='';
}
</script>

<style></style>