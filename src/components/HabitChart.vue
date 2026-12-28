<template>
  <div>
    <h2>Weekly Habit Completion (%)</h2>
    <canvas ref="chartCanvas"></canvas>
  </div>
</template>

<script setup>
import { onMounted, ref, watch } from 'vue'
import { Chart } from 'chart.js/auto'

const props = defineProps({
  habits: {
    type: Array,
    default: () => []
  }
})

const chartCanvas = ref(null)
let chartInstance = null

function renderChart() {
  // Generate last 7 days
  const dates = []
  const today = new Date()
  for (let i = 0; i < 7; i++) {
    const d = new Date(today)
    d.setDate(today.getDate() - i)
    dates.unshift(d.toISOString().split('T')[0])
  }

  // Build datasets: each habit is a stack segment
  const habitDatasets = props.habits.map(habit => {
    const data = dates.map(date => habit.history[date] ? 1 / props.habits.length : 0)
    return {
      label: habit.name,
      data,
      backgroundColor: getRandomColor(),
      stack: 'habits'
    }
  })

  // Trend line dataset: average completion per day
  const trendData = dates.map(date => {
    const completed = props.habits.filter(h => h.history[date]).length
    return completed / (props.habits.length || 1)
  })

  const trendDataset = {
    label: 'Daily Average',
    data: trendData,
    type: 'line',
    borderColor: '#000',
    borderWidth: 2,
    fill: false,
    tension: 0.3,
    yAxisID: 'y'
  }

  if (chartInstance) chartInstance.destroy()

  chartInstance = new Chart(chartCanvas.value, {
    type: 'bar',
    data: {
      labels: dates,
      datasets: [...habitDatasets, trendDataset]
    },
    options: {
      responsive: true,
      plugins: {
        tooltip: {
          callbacks: {
            label: ctx => {
              if (ctx.dataset.type === 'line') {
                return `Average: ${(ctx.raw * 100).toFixed(0)}%`
              }
              return `${ctx.dataset.label}: ${ctx.raw ? 'Done' : 'Missed'}`
            }
          }
        }
      },
      scales: {
        x: {
          stacked: true
        },
        y: {
          stacked: true,
          min: 0,
          max: 1,
          ticks: {
            callback: value => `${value * 100}%`
          }
        }
      }
    }
  })
}

// Helper to give each habit a different color
function getRandomColor() {
  const colors = ['#4caf50', '#2196f3', '#ff9800', '#9c27b0', '#f44336']
  return colors[Math.floor(Math.random() * colors.length)]
}

onMounted(renderChart)
watch(() => props.habits, renderChart, { deep: true })

const chartData = {
  labels: ['Completed', 'Pending'],
  datasets: [
    {
      label: 'Habit Progress',
      data: [completed, pending],
      backgroundColor: [
        'rgba(0, 114, 255, 0.7)',   // Blue
        'rgba(67, 206, 162, 0.7)',  // Green
        'rgba(251, 192, 45, 0.7)'   // Yellow
      ],
      borderColor: [
        '#0072ff',
        '#43cea2',
        '#fbc02d'
      ],
      borderWidth: 2
    }
  ]
}

</script>
