<script setup>
import { ref } from 'vue';
import { useToast } from 'vue-toastification';

const text = ref('')
const amount = ref('')
const toast = useToast();
const emit = defineEmits(['add-transaction'])
const onSubmit = () =>{
    if(!text.value || !amount.value) {
        toast.error('Please add a text and amount', {
            position: "top-right",
            timeout: 5000,
            closeOnClick: true,
            pauseOnFocusLoss: true,
            pauseOnHover: true,
            draggable: true,
            draggablePercent: 0.6,
            showCloseButtonOnHover: false,
            hideProgressBar: true,
            closeButton: "button",
            icon: true,
            rtl: false
        });
        return
    }

    const newTransaction = {
        id: Math.floor(Math.random() * 100000000),
        text: text.value,       //text.value
        amount: +amount.value
    }
    emit('add-transaction', newTransaction)

    text.value = ''
    amount.value = ''
}

</script>

<template>
    <h3>Add new Transaction</h3>
    <form id="form" @submit.prevent="onSubmit">
        <div class="form-control">
            <label for="text">Text</label>
            <input type="text" id="text" v-model="text" placeholder="Enter text ..."/>
        </div>
         <div class="form-control">
            <label for="amount">Amount <br/> (negative - expense, positive - income)</label>
            <input type="text" id="amount" v-model="amount" placeholder="Enter amount ..."/>
        </div>
        <button class="btn">Add transaction</button>

    </form>
  
</template>


<style>
input::placeholder {
  color: #fffbfb; /* change to any color you like */
  opacity: 1;  /* optional, ensures it's fully visible */
}

</style>