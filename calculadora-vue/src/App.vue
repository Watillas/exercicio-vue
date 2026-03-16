<script setup>
import { reactive, computed } from 'vue';

// Criamos um objeto reativo para armazenar os dados
const estado = reactive({
  numero1: 0,
  numero2: 0,
  operacao: 'somar',
});

// A lógica do cálculo fica dentro de um 'computed'
// Ele será recalculado automaticamente sempre que numero1, numero2 ou operacao mudarem
const resultado = computed(() => {
  const { numero1, numero2, operacao } = estado;
  
  switch (operacao) {
    case 'subtrair':
      return numero1 - numero2;
    case 'multiplicar':
      return numero1 * numero2;
    case 'dividir':
      return numero2 !== 0 ? numero1 / numero2 : 'Erro (divisão por zero)';
    default:
      return numero1 + numero2;
  }
});
</script>

<template>
  <div class="container">
    <h1>Calculadora Vue</h1>

    <input type="number" v-model.number="estado.numero1" placeholder="Número 1">
    
    <select v-model="estado.operacao">
      <option value="somar">+</option>
      <option value="subtrair">-</option>
      <option value="multiplicar">*</option>
      <option value="dividir">/</option>
    </select>

    <input type="number" v-model.number="estado.numero2" placeholder="Número 2">

    <div class="resultado">
      <h2>Resultado: {{ resultado }}</h2>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 320px;
  margin: 50px auto;
  text-align: center;
  font-family: sans-serif;
}
input, select {
  display: block;
  width: 100%;
  margin: 10px 0;
  padding: 10px;
  font-size: 1.2rem;
}
.resultado {
  margin-top: 20px;
  padding: 10px;
  background-color: #f0f0f0;
  border-radius: 8px;
}
</style>