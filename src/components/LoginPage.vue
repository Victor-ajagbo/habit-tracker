<template>
  <div class="auth-page">
    <h2>Login</h2>
    <form @submit.prevent="handleLogin">
      <input type="email" v-model="email" placeholder="EMAIL" required />
      <input type="password" v-model="password" placeholder="PASSWORD" required />
      <button type="submit" class="btn-primary">Login</button>
    </form>

    <!-- Links -->
    <div class="auth-links">
      <a href="#">Forgot password?</a>
      <p>Don’t have an account? 
        <a @click="$emit('showCreateAccount')">Create one</a>
      </p>
        <!-- Back button -->
    <button class="btn-back" @click="$emit('showWelcome')">← Back to Welcome</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const email = ref('')
const password = ref('')

function handleLogin() {
  console.log('Login with:', email.value, password.value)
}
</script>


<style>

.auth-page {
  width: 100%;
  height: 100vh;   /* full screen takeover */
  margin: 0;
  padding: 40px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #fff;
}

.auth-page h2 {
  margin-bottom: 20px;
  font-size: 2em;
}

.auth-page input {
  display: block;
  width: 100%;
  max-width: 350px;
  margin: 12px 0;
  padding: 12px;
  border-radius: 8px;
  border: none;
  outline: none;
}

.btn-primary {
  width: 100%;
  max-width: 350px;
  padding: 12px;
  border: none;
  border-radius: 20px;
  background: #4285f4; /* blue */
  color: #fff;
  cursor: pointer;
  font-size: 1em;
  transition: background 0.3s ease;
}

.btn-primary:hover {
  background: #3367d6;
}

.auth-links {
  margin-top: 15px;
  font-size: 0.9em;
  text-align: center;
}

.auth-links a {
  color: #66a6ff;
  cursor: pointer;
  text-decoration: underline;
}

</style>