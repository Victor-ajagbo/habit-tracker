<template>
  <div class="auth-page">
    <img src="/my-logo.png" alt="Habitual Logo" class="auth-logo" />
    <h2>Create Your Habitual Account</h2>
    <p>Start building your best self today.</p>

    <!-- Social sign-up -->
    <button class="btn-google">Sign Up with Google</button>
    <button class="btn-apple">Sign Up with Apple</button>

    <p class="divider">or continue with email</p>

    <!-- Email sign-up -->
    <form @submit.prevent="handleSignup">
      <input type="text" v-model="name" placeholder="Name" required />
      <input type="email" v-model="email" placeholder="Email" required />
      <input type="password" v-model="password" placeholder="Password" required />
      <input type="password" v-model="confirmPassword" placeholder="Confirm Password" required />
      <button type="submit" class="btn-primary">Create Account</button>
    </form>

    <!-- Links -->
    <div class="auth-links">
      <a @click="$emit('showLogin')">Already have an account? Sign in</a>
    </div>

    <p class="terms">By continuing, you agree to our Terms of Service and Privacy Policy.</p>
     <!-- Back button -->
    <button class="btn-back" @click="$emit('showWelcome')">← Back to Welcome</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const password = ref('')
const confirmPassword = ref('')

function handleSignup() {
  if (password.value !== confirmPassword.value) {
    alert('Passwords do not match!')
    return
  }
  console.log('Create account with:', name.value, email.value, password.value)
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



.auth-logo {
  height: 50px;
  margin-bottom: 20px;
}

.auth-page h2 {
  margin-bottom: 10px;
  font-size: 1.8em;
}

.auth-page p {
  margin-bottom: 20px;
}

.auth-page input {
  display: block;
  width: 100%;
  margin: 12px 0;
  padding: 12px;
  border-radius: 8px;
  border: none;
  outline: none;
}

.btn-google, .btn-apple, .btn-primary {
  width: 100%;
  padding: 12px;
  border: none;
  border-radius: 20px;
  color: #fff;
  cursor: pointer;
  font-size: 1em;
  margin: 8px 0;
}

.btn-google { background: #db4437; }   /* red */
.btn-apple { background: #000; }       /* black */
.btn-primary { background: #4285f4; }  /* blue */

.divider {
  margin: 20px 0;
  font-size: 0.9em;
  color: #ccc;
}

.auth-links {
  margin-top: 15px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.auth-links a {
  color: #66a6ff;
  cursor: pointer;
  text-decoration: underline;
}

.terms {
  margin-top: 20px;
  font-size: 0.8em;
  color: #aaa;
}


</style>