<script setup>
import GroceriesTable from './components/GroceriesTable.vue';
import {ref} from 'vue';

const products = ref([
    {name: 'Rijst', price: 1.0, quantity: 0},
    {name: 'Broccoli', price: 0.99, quantity: 0},
    {name: 'Koekjes', price: 1.2, quantity: 0},
    {name: 'Noten', price: 2.99, quantity: 0},
]);

const addProduct = product => {
    products.value.push(product);
};
</script>

<template>
    <GroceriesTable :products="products" @addProduct="addProduct" />
</template>
