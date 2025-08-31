<script setup>
import { computed, reactive } from 'vue';
import BasketTable from './components/BasketTable.vue';

const basket = reactive([
	{
		id: 1,
		name: 'Blue Flower Print Crop Top',
		color: 'Yellow',
		size: 'M',
		price: 29.0,
		quantity: 1,
		imageUrl: './assets/crop-top.png',
	},
	{
		id: 2,
		name: 'Levender Hoodie',
		color: 'Levender',
		size: 'XXL',
		price: 119.0,
		quantity: 1,
		imageUrl: './assets/hoodie.png',
	},
	{
		id: 3,
		name: 'Black Sweatshirt',
		color: 'Black',
		size: 'XXL',
		price: 123.0,
		quantity: 1,
		imageUrl: './assets/sweatshirt.png',
	},
]);

const increaseItemQuantity = (item) => {
	item.quantity++;
};

const decreaseItemQuantity = (item) => {
	if (item.quantity === 1) {
		return;
	}

	item.quantity--;
};

const removeItem = (index) => {
	basket.splice(index, 1);
};
</script>

<template>
	<div class="container basket">
		<BasketTable
			:basket="basket"
			@increase="increaseItemQuantity"
			@decrease="decreaseItemQuantity"
			@remove="removeItem"
		/>
	</div>
</template>

<style scoped>
.container {
	max-width: 1200px;
	margin: 0 auto;
	background-color: #fff;
}
</style>
