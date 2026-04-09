<script setup>
import TheCart from '@/components/TheCart.vue';
import TheHeader from '@/components/TheHeader.vue';
import TheNavigation from '@/components/TheNavigation.vue';

import {ref} from 'vue';

const arrProduct = ref([
  {
    id:1,
    name:"Чизбургер-пицца",
    img:'/src/assets/img/piza.png',
    default_prise:395,
  },

])

</script>

<template>
  <TheHeader/>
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