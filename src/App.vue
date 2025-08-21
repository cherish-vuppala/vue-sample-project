

<script setup>
import { ref } from 'vue'
import Todo from './Todo.vue'

const textInput = ref('')
const checked = ref(false)
const picked = ref('one')
const multichecked = ref([])
const selected = ref('')
const multiSelected = ref([])

const list = ref([{id: 1, text: 'Todo 1'}, {id: 2, text: 'Todo 2'}])

</script>

<template>
  <input type="text" v-model="textInput">
  <p>Text: {{ textInput }}</p>

  <input type="checkbox" v-model="checked">
  <p>Checked: {{ checked }}</p>


  <input type="radio" value="one" v-model="picked">
  <input type="radio" value="two" v-model="picked">
  <p>Picked: {{ picked }}</p>

  <input type="checkbox" value="Jack" id="jack" v-model="multichecked">
  <label for="jack">Jack</label>
  <input type="checkbox" value="John" id="john" v-model="multichecked">
  <label for="john">John</label>
  <input type="checkbox" value="Jill" id="jill" v-model ="multichecked">
  <label for="jill">Jill</label>
  <p>Multi-checked: {{ multichecked }}</p>

  <select v-model="selected">
    <option disabled value="">Please select one</option>
    <option>A</option>
    <option>B</option>
    <option>C</option>
  </select>
  <p>Selected: {{ selected }}</p>

  <select v-model="multiSelected" multiple>
    <option disabled value="">Please select one or more</option>
    <option>A</option>
    <option>B</option>
    <option>C</option>
  </select>
  <p>Multi-selected: {{ multiSelected }}</p>

  <ol>
    <Todo v-for="item in list" :todo="item" :key="item.id"></Todo>
  </ol>

</template>

<style>
</style>

