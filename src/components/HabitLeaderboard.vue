<template>
  <div>
    <h2>Habit Leaderboard</h2>
    <ol>
      <li v-for="(habit, index) in sortedHabits" :key="habit.name">
        <span class="medal">{{ getMedal(index) }}</span>
        <strong>{{ habit.name }}</strong> — {{ calculateProgress(habit, dates) }}%
      </li>
    </ol>
  </div>
</template>

<script setup>
import { computed } from 'vue'

// ✅ Correct way to define props in <script setup>
const props = defineProps({
  habits: {
    type: Array,
    default: () => []
  },
  calculateProgress: {
    type: Function,
    required: true
  }
})

// Generate last 7 days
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

// Sort habits by progress
const sortedHabits = computed(() => {
  return [...props.habits].sort((a, b) => {
    return props.calculateProgress(b, dates.value) - props.calculateProgress(a, dates.value)
  })
})

// Medal assignment
function getMedal(index) {
  if (index === 0) return '🥇'
  if (index === 1) return '🥈'
  if (index === 2) return '🥉'
  return ''
}
</script>

<style scoped>
h2 {
  margin-top: 20px;
}
ol {
  padding-left: 20px;
}
li {
  margin-bottom: 8px;
  font-size: 16px;
}
.medal {
  margin-right: 8px;
}
</style>
