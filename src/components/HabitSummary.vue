<template>
  <div>
    <h2>Weekly Habit Summary</h2>
    <div v-for="(habit, index) in habits" :key="index" class="summary-row">
      <span class="habit-name">{{ habit.name }}</span>
      <div class="progress-bar">
        <div 
          class="progress-fill" 
          :style="{
            width: calculateProgress(habit, dates) + '%',
            background: getColor(calculateProgress(habit, dates))
          }">
        </div>
      </div>
      <span>{{ calculateProgress(habit, dates) }}%</span>
    </div>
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

// Color coding function
function getColor(progress) {
  if (progress >= 70) return '#4caf50'   // green for strong habits
  if (progress >= 40) return '#ff9800'   // orange for medium
  return '#f44336'                       // red for weak habits
}
</script>

<style scoped>
.summary-row {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
}
.habit-name {
  width: 120px;
  font-weight: bold;
}
.progress-bar {
  flex: 1;
  height: 14px;
  background: #eee;
  border-radius: 7px;
  margin: 0 10px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  transition: width 0.3s ease, background 0.3s ease;
}
/* Base progress bar */
.progress-bar {
  height: 20px;
  border-radius: 10px;
  overflow: hidden;
  background: #e0e0e0;
  margin: 8px 0;
}

/* Fill colors */
.progress-fill {
  height: 100%;
  transition: width 0.6s ease;
}

/* Color themes */
.progress-fill.blue {
  background: linear-gradient(90deg, #0072ff, #00c6ff);
}
.progress-fill.green {
  background: linear-gradient(90deg, #43cea2, #185a9d);
}
.progress-fill.yellow {
  background: linear-gradient(90deg, #fbc02d, #fdd835);
}

</style>
