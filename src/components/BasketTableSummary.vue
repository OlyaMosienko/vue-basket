<script setup>
import { computed } from 'vue';

const props = defineProps({
	totalPrice: {
		type: String,
		required: true,
	},
});

const totalTax = computed(() => {
	const tax = props.totalPrice * 0.1;

	return tax.toFixed(2);
});
</script>

<template>
	<td colspan="5">
		<div class="basket-table__summary">
			<p class="basket-table__total">
				Total <b>${{ totalPrice }}</b>
			</p>
			<p>Tax ${{ totalTax }}</p>
		</div>
	</td>
</template>

<style scoped>
.basket-table__summary {
	text-align: right;
}

.basket-table__total {
	font-size: 1.4rem;
}
</style>
