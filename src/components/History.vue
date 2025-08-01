<script setup>
const props = defineProps({
    transactions: Array,
    required: true,
})

const emit = defineEmits(['delete-transaction'])

const deleteTransaction = (id) => {
    emit('delete-transaction', id)
}

</script>

<template>
    <h3>History</h3>
    <ul class="list">
        <li v-for="txn in transactions" :key='txn.id' :class="txn.amount<0 ? 'minus' : 'plus' ">
            {{ txn.text }} <span>Rs {{ txn.amount }}</span> <button @click="deleteTransaction(txn.id)" class="delete-btn">x</button>

        </li>
        <!-- <li class="minus">
            Credited <span>-$400</span> <button class="delete-btn">x</button>
        </li>
        <li class="plus">
            Debited <span>$400</span> <button class="delete-btn">x</button>
        </li> -->
    </ul>
  
</template>


<style scoped>
.minus{
    color: red;
}
.plus{
    color: green;
}

</style>