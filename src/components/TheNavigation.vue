<script setup>

import { ref } from "vue";


const arrCategori = ref(['Все','Мясные','Вегетарианская','Гриль','Острые','Закрытые'])

const activ_categori = ref('Все')

</script>

<template>
  <div class="TheNavigation">
    <div class="TheNavigation__left">
      <div
        v-for="el in arrCategori"
        :key="el"
        class="button"
        @click="activ_categori = el"
        :class="{'active' : el === activ_categori}"
        >
        {{ el }}
      </div>
    </div>
    
  </div>

</template>

<style scoped>
.TheNavigation__left {
  display: flex;
  gap: 8px; /* Отступы между кнопками */
}

.button {
  padding: 14px 20px;
  cursor: pointer;
  border-radius: 30px;
  background-color: #f9f9f9;
  transition: background-color 0.2s;
}

/* Стили для активной кнопки */
.button.active {
  color: white;
  background: #282828;
}


</style>