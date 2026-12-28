<template>
  <div>
    <h2>Add a New Habit</h2>
    <form @submit.prevent="addHabit">
      <input v-model="habitName" placeholder="Enter habit name" />
      <button type="submit">Add Habit</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// reactive input value
const habitName = ref('')

// ✅ define emit properly
const emit = defineEmits(['habit-added'])

function addHabit() {
  if (habitName.value.trim() !== '') {
    emit('habit-added', habitName.value) // send event to App.vue
    habitName.value = '' // clear input
  }
}
</script>
