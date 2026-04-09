
<script setup>


import { ref } from 'vue';

const thicknessOptions = ref([
  { id: 'thin',
   name: 'Тонкая',
    price: 1},
  { id: 'regular', name: 'Обычная', price: 1.05},
]);


const newOptions = ref([
  {
    id: 'smal',
    name: '26 см.',
    price: 1,
  },
  {
    id: 'normal',
    name: '30 см.',
    price: 1.05,
  },
  {
    id: 'long',
    name: '40 см.',
    price: 1.08,
  }
])
const selectOPh = ref('thin');

const selectedOPh  = (id) => {
  selectOPh .value = id;
};



const props = defineProps({
    id: Number,
    name: String,
    img: String,
    default_prise: Number,
});

const selectedOption = ref('thin');

const selectOption = (id) => {
  selectedOption.value = id;
};



</script>

<template>

  <div class="TheCart">
    <img :src='img' alt="">

    <h3>{{ name }}</h3>

    <div
      v-for="option in thicknessOptions"
      
      :key="option.id"
      :class="['tab', { active: selectedOption === option.id }]"
      @click="selectOption(option.id)"
      
    >
      <div>{{ option.name }}</div>
    </div>
    <div
     v-for="value in newOptions"
     :key="value.id"
     :class="['tab', { active: selectOPh === value.id }]"
     @click="selectedOPh(value.id)"
    >
    <div>{{ value.name }}</div>
    </div>

    <span> {{ thicknessOptions[0].id == selectedOption? default_prise : default_prise * thicknessOptions[1].price   }}</span>


  </div>

</template>

<style scoped>
.tab {
  cursor: pointer;
  padding: 8px 16px;
  border: 1px solid #fe5f1e;
  

  margin: 4px;
  border-radius: 4px;

}


.tab.active {
  background-color: #fe5f1e;
  color: white;
  
}

.TheCart {
  border: 1px solid #eee;
  padding: 15px;
  border-radius: 8px;
  margin: 10px;
  display: flex;
  flex-direction: column;
  max-width: 280px;
}
</style>