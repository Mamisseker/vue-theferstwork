
<script setup>
import TheCart from '@/components/TheCart.vue';
import TheNavigation from '@/components/TheNavigation.vue';
import {ref} from 'vue';

const arrProduct = ref([
  {
    id:1,
    name:"Чизбургер-пицца",
    img:"../assets/img/image 2.png",
    default_prise:395,
  },
  
])

</script>

<template>
  <TheNavigation/>

  <TheCart
    v-for="el in arrProduct"
    :key="el.id"
    :name="el.name"
    :img="el.img"
    :default_prise="el.default_prise"
  />
</template>

<style>

</style>
