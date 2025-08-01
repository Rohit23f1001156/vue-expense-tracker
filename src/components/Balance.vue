<script setup>
const props = defineProps({
    total:{
        type:Number,
        required: true,
    },
    income:{
        type:Number,
        required:true,
    },
    expense:{
        type:Number,
        required:true,
    },
})
    
</script>

<template>
    <div class="container"></div>
    <h4>Your Balance:</h4>
    <h1 id="balance">Rs {{ total }}</h1>

    <div class="inc-exp-container">
        <div>
            <h4>Income</h4>
            <p id="money-plus" class="money-plus">+Rs {{ income }}</p>
        </div>
        <div>
            <h4>Expense</h4>
            <p id="money-minus" class="money-minus">
                Rs {{ expense }}
            </p>
        </div>
        
        

    </div>
</template>


<style scoped>
#money-plus{
    color: green;
}
#money-minus{
    color: red;
}
#balance{
    color:rgb(250, 237, 0)
}

</style>