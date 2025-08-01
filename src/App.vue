<script setup>
import { RouterLink, RouterView } from 'vue-router'
import Balance from './components/Balance.vue';
import History from './components/History.vue';
import AddTransaction from './components/AddTransaction.vue';
import { computed, onMounted, ref } from 'vue';
import { useToast } from 'vue-toastification';

const toast = useToast();
const transactions = ref([])


onMounted(() =>{
  const savedTransactions = JSON.parse(localStorage.getItem('transactions'))
  if(savedTransactions){
    transactions.value = savedTransactions
  }
})

//total amount
const total = computed( () =>{
  return transactions.value.reduce((acc,txn) => {
    return acc + txn.amount
  },0)
})


//total income calc
const income = computed ( () =>{
  return transactions.value
          .filter( (txn) =>{
            return txn.amount > 0;
          })
          .reduce((acc,txn) => {
            return acc + txn.amount
          },0)
          .toFixed(2);
})


// total expense calc
const expense = computed ( () =>{
  return transactions.value
          .filter( (txn) =>{
            return txn.amount < 0;
          })
          .reduce((acc,txn) => {
            return acc + txn.amount
          },0).toFixed(2);
})


// Add transaction
const handleTransaction = (txn) => {
  transactions.value.push({
    id: txn.id,
    text: txn.text,
    amount: txn.amount
  })

  saveToLocalStorage()


  toast.success('Transaction added', {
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
  })
}


// delete transaction
const handleDeletion = ((id)=>{
  transactions.value = transactions.value.filter( (txn) =>{
      return txn.id !== id
  })

  saveToLocalStorage()

  toast.success("Transaction deleted successfully!")
})


//saving to local storage
const saveToLocalStorage = () =>{
  localStorage.setItem('transactions', JSON.stringify(transactions.value))
}
</script>

<template>
  <header>
    <h1>Hello! This is my expense tracker</h1>
      <!-- <nav>
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
      </nav> -->
      <div class="container">
          <Balance :total="total" :income="+income" :expense="+expense"/>
          <History :transactions="transactions" @delete-transaction="handleDeletion"/>
          <AddTransaction @add-transaction="handleTransaction"/>
      </div>
      
  </header>

  <RouterView />
</template>

<style scoped>
h1{
  color: aquamarine;
}

</style>



