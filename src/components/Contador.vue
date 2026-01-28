<template>
  <h1>HOLA MUNDO</h1>
  <p>{{ contador }}</p>
  <button @click="incrementar">INCREMENTAR</button>
  <button @click="decrementar">DECREMENTAR</button>
</template>

<script setup>
import {ref} from 'vue';
const contador = ref(0);
const incrementar = () =>{
  contador.value++;
}
const decrementar = () =>{
  contador.value--;
}
</script>

<style scoped>
p {
  color: red;
}
</style>
