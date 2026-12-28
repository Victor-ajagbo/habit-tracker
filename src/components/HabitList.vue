<template>
  <div>
    <h2>My Habits</h2>
    <table>
      <thead>
        <tr>
          <th>Habit</th>
          <th v-for="date in dates" :key="date">{{ date }}</th>
          <th>Progress</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(habit, index) in habits" :key="index">
          <td>{{ habit.name }}</td>
          <td v-for="date in dates" :key="date">
            <input 
              type="checkbox" 
              :checked="habit.history[date] || false" 
              @change="$emit('toggle-habit', index, date)" 
            />
          </td>
          <td>
            <div class="progress-bar">
              <div 
                class="progress-fill" 
                :style="{ width: calculateProgress(habit, dates) + '%' }">
              </div>
            </div>
            {{ calculateProgress(habit, dates) }}%
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { computed } from 'vue'

defineProps({
  habits: {
    type: Array,
    default: () => []
  },
  calculateProgress: {
    type: Function,
    required: true
  }
})

const dates = computed(() => {
  const arr = []
  const today = new Date()
  for (let i = 0; i < 7; i++) {
    const d = new Date(today)
    d.setDate(today.getDate() - i)
    arr.unshift(d.toISOString().split('T')[0])
  }
  return arr
})
</script>

<style scoped>
table {
  border-collapse: collapse;
  margin-top: 15px;
}
th, td {
  border: 1px solid #ccc;
  padding: 8px;
  text-align: center;
}
.progress-bar {
  width: 100px;
  height: 12px;
  background: #eee;
  border-radius: 6px;
  overflow: hidden;
  display: inline-block;
  margin-right: 5px;
}
.progress-fill {
  height: 100%;
  background: #4caf50;
  transition: width 0.3s ease;
}
</style>
