<template>

<div class="filters">

<input
v-model="searchQuery"
placeholder="Поиск по названию или автору..."
/>

<div class="buttons">

<button
v-for="option in filterOptions"
:key="option.value"
@click="$emit('update:filter',option.value)"
:class="{active: filter===option.value}"
>

{{ option.label }}

</button>

</div>

<p class="stats">

Всего: {{ total }} |
Прочитано: {{ completed }} |
Осталось: {{ total-completed }}

</p>

</div>

</template>

<script setup>

import { computed } from 'vue'

const props = defineProps(['filter','books'])
defineEmits(['update:filter'])

const searchQuery = defineModel('searchQuery')

const filterOptions=[

{value:'all',label:'Все'},
{value:'unread',label:'Непрочитанные'},
{value:'read',label:'Прочитанные'}

]

const total = computed(()=>props.books.length)

const completed = computed(()=>props.books.filter(b=>b.completed).length)

</script>

<style scoped>

.filters{
background:white;
padding:20px;
border-radius:8px;
box-shadow:0 2px 4px rgba(0,0,0,0.1);
margin-bottom:20px;
}

input{
width:100%;
padding:10px;
margin-bottom:10px;
border:1px solid #ddd;
border-radius:4px;
}

.buttons{
display:flex;
gap:10px;
margin-bottom:10px;
}

button{
padding:8px 16px;
border:1px solid #ddd;
background:white;
border-radius:4px;
cursor:pointer;
}

button.active{
background:#4CAF50;
color:white;
}

.stats{
color:#666;
font-size:0.9em;
}

</style>