<script setup>
import { ref } from 'vue';

const numbers = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '0', '.']
const operations = {
  '+': (a, b) => a + b,
  '-': (a, b) => a - b,
  '*': (a, b) => a * b,
  '/': (a, b) => a / b
}
const shouldReset = ref(false)
const currentValue = ref("")
const previousValue = ref("")
const operator = ref(null)

function appendNumber(number) {
  if (shouldReset.value) {
    currentValue.value = ""
    shouldReset.value = false
  }

  if (number === '.' && currentValue.value.includes('.')) return
  currentValue.value += number
}

function chooseOperator(op) {
  if (currentValue.value === "") return
  if (operator.value && currentValue.value === "") return
  operator.value = op
  previousValue.value = currentValue.value
  currentValue.value = ""
}

function calculate() {
  const prev = parseFloat(previousValue.value)
  const current = parseFloat(currentValue.value)

  if (isNaN(prev) || isNaN(current)) return
  const operation = operations[operator.value]
  if (!operation) return

  const result = operation(prev, current)
  currentValue.value = result.toString()
  operator.value = null
  previousValue.value = ""
  shouldReset.value = true
}

function clearAll() {
  currentValue.value = ""
  previousValue. value = ""
  operator.value = null
}

function deleteLast() {
  //slice elimina el ultimo caracter 12 => 1
  currentValue.value = currentValue.value.slice(0, -1)
}
</script>
<template>
  <h1>Calculadora</h1>
  <p> {{ previousValue }} {{ operator }}</p>
  <h2> {{ currentValue || 0 }}</h2>
  <button @click="deleteLast"><=</button>
  <button @click="clearAll">C</button>
  <button v-for="num in numbers" :key="num" @click="appendNumber(num)"> {{ num }}</button>
  <button v-for="op in Object.keys(operations)" :key="op" @click="chooseOperator(op)"> {{ op }}</button>
  <button @click="calculate">=</button>
</template>