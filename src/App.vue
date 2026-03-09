<script setup>
import { reactive, computed } from 'vue';

const estado = reactive({
  num1: 0,
  num2: 0,
  operacao: 'soma',
});

const resultado = computed(() => {
  const { num1, num2, operacao } = estado;

  switch (operacao) {
    case 'soma': return num1 + num2;
    case 'subtracao': return num1 - num2;
    case 'multiplicacao': return num1 * num2;
    case 'divisao': return num2 !== 0 ? num1 / num2 : "Erro: Divisão por 0";
    default: return 0;
  }
});
</script>

<template>
  <div class="container">
    <h1>Calculadora Vue</h1>

    <div class="calculadora">
      <input type="number" v-model.number="estado.num1" placeholder="0">

      <select v-model="estado.operacao">
        <option value="soma">+</option>
        <option value="subtracao">-</option>
        <option value="multiplicacao">x</option>
        <option value="divisao">÷</option>
      </select>

      <input type="number" v-model.number="estado.num2" placeholder="0">
    </div>

    <div class="display-resultado">
      <h2>Resultado: <span>{{ resultado }}</span></h2>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 400px;
  margin: 200px auto;
  text-align: center;
  font-family: sans-serif;
}

.calculadora {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-bottom: 20px;
}

input,
select {
  padding: 10px;
  border-radius: 4px;
  border: 1px solid #b4b4b4;
}

.display-resultado {
  background: #f4f4f4;
  padding: 10px;
  border-radius: 8px;
}

span {
  color: #6542b8;
}
</style>