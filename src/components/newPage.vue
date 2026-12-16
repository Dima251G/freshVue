<script setup>
import { reactive, ref } from 'vue';


const per = ref()

function ch() {
    per.value -= 1
}


// per.value = "Хочу спать"

const per2 = reactive({
    a: 12,
    b: 24,
    c: 56,
})

per2.c = "meaw"


</script>

<template>

    <!-- <div>Переменная</div>
    <div>Делится на 2</div>
    <div>Делится на 3</div>
    <div>Делится на 4</div>
    <button class="btn">+1</button>
    <button class="btn">-1</button>



    <div v-if="per == 2">
        {{ per }}
    </div>

    <div>
        {{ per2.c }}
    </div>

  <h1> Доброе утречко</h1> 
    <button @click="ch">Жмяк</button> -->



    <div>
        <input type="text" v-model="per" placeholder="Введите число" />
        <button @click="showValue">Жмяк</button>
        <div>{{ per }}</div>
    </div>
</template>



<style scoped>
.btn {
    display: flex;
    align-self: center;
    width: 200px;
}
</style>