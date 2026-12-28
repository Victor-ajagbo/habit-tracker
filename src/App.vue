<script setup>
import { ref, watch } from 'vue'
import AddHabit from './components/AddHabit.vue'
import HabitList from './components/HabitList.vue'
import HabitSummary from './components/HabitSummary.vue'
import HabitLeaderboard from './components/HabitLeaderboard.vue'
import HabitChart from './components/HabitChart.vue'
import WelcomePage from './components/WelcomePage.vue'  // ✅ use WelcomePage
import LoginPage from './components/LoginPage.vue'
import CreateAccountPage from './components/CreateAccountPage.vue' 

const started = ref(false)
const habits = ref(JSON.parse(localStorage.getItem('habits') || '[]'))
const showLogin = ref(false)
const showCreateAccount = ref(false)

function addHabit(habitName) {
  habits.value.push({ name: habitName, history: {} })
}
function toggleHabit(index, date) {
  const habit = habits.value[index]
  habit.history[date] = !habit.history[date]
}
function calculateProgress(habit, dates) {
  const completed = dates.filter(date => habit.history[date]).length
  return Math.round((completed / dates.length) * 100)
}
watch(habits, (newVal) => {
  localStorage.setItem('habits', JSON.stringify(newVal))
}, { deep: true })
</script>

<template>
  <div>
    <nav class="navbar">
  <div class="nav-left">
    <img src="/my-logo.png" alt="Habitual Logo" class="nav-logo-img" />
    <span class="nav-logo-text">HABITUAL</span>
  </div>

  <div class="nav-right">
    <div class="nav-links button">
    <button class="btn-login" @click="showLogin = true; showCreateAccount = false">Login</button>
    <button class="btn-create" @click="showCreateAccount = true; showLogin = false">Create Account</button>
  </div>
  </div>
</nav>

    <transition name="fade" mode="out-in">
      <div>
        <LoginPage 
  v-if="showLogin" 
  @showCreateAccount="showCreateAccount = true; showLogin = false" 
/>

<CreateAccountPage 
  v-else-if="showCreateAccount" 
  @showLogin="showLogin = true; showCreateAccount = false" 
/>

       <!-- Show Login or Create Account -->
      <LoginPage v-if="showLogin" />
      <CreateAccountPage v-else-if="showCreateAccount" />

      <!-- Show WelcomePage with sections -->
      <WelcomePage v-else-if="!started" @start-tracking="started = true" />

      <!-- Tracker view -->
      <div v-else key="tracker" class="tracker">
        <h1>My Habit Tracker</h1>
        <div class="card green"><AddHabit @habit-added="addHabit" /></div>
        <div class="card blue"><HabitList :habits="habits" @toggle-habit="toggleHabit" :calculate-progress="calculateProgress" /></div>
        <div class="card purple"><HabitSummary :habits="habits" :calculate-progress="calculateProgress" /></div>
        <div class="card orange"><HabitLeaderboard :habits="habits" :calculate-progress="calculateProgress" /></div>
        <div class="card teal"><HabitChart :habits="habits" :calculate-progress="calculateProgress" /></div>
      </div>
      </div>
    </transition>
  </div>
</template>

<style scoped>
body {
  margin-top: 70px; /* pushes content down so navbar is visible */
  padding-top: 70px; /* ✅ pushes content down below navbar */
}

.tracker {
  min-height: 100vh;
  padding: 40px;
  background: linear-gradient(135deg, #d4fc79, #96e6a1, #89f7fe, #66a6ff);
  background-size: 400% 400%;
  animation: gradientShift 15s ease infinite;
}
.tracker h1 {
  text-align: center;
  font-size: 2.2em;
  margin-bottom: 30px;
  color: #2c3e50;
}
.card {
  background: #fff;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 6px 12px rgba(0,0,0,0.1);
}
.green { border-left: 6px solid #4caf50; }
.blue { border-left: 6px solid #2196f3; }
.purple { border-left: 6px solid #9c27b0; }
.orange { border-left: 6px solid #ff9800; }
.teal { border-left: 6px solid #009688; }

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: scale(0.95);
}
.navbar {
  display: flex;
  justify-content: space-between; /* logo left, buttons right */
  align-items: center;
  background: rgba(0,0,0,0.6);
  padding: 12px 24px;
  position: fixed;
  top: 0;
  width: 90%;
  z-index: 2000;
  color: #fff;
}

.nav-left {
  display: flex;
  align-items: center;
  gap: 10px; /* space between logo and text */
}

.nav-logo-img {
  height: 32px;
  width: auto;
}

.nav-logo-text {
  font-size: 1.5em;
  font-weight: bold;
  letter-spacing: 1px;
}

.nav-right {
  display: flex;   /* ✅ keeps buttons side by side */
  gap: 12px;       /* ✅ spacing between buttons */
  align-items: center;
}

.btn-login {
  padding: 8px 16px;
  margin-right: 20px;
  border: none;
  border-radius: 20px;
  background: #ff9800; /* orange */
  color: #fff;
  cursor: pointer;
}

.btn-create {
  padding: 8px 16px;
  border: none;
  border-radius: 20px;
  background: #43cea2; /* green */
  color: #fff;
  cursor: pointer;
}

.nav-links button:hover {
  background: lightblue;
  transform: scale(1.05);
}

</style>
