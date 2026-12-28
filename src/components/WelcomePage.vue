<template>
  <div class="welcome">
    <!-- Logo fixed top-left with background box -->
    <div class="logo-box">
      <img :src="logo" alt="Habitual Logo" class="logo-fixed" />
    </div>

    <!-- Hero Section with custom background -->
    <section id="hero" class="hero animate" :style="{ backgroundImage: `url(${heroBg})` }">
      <div class="hero-content">
        <h1>Welcome to HABITUAL 🎉</h1>
        <p>Build Your Best Self</p>
        <!-- ✅ Use imported variable instead of hardcoded path -->
        <img 
          :src="heroBtn" 
          alt="Get Started" 
          class="hero-btn" 
          @click="$emit('start-tracking')" 
        />
        <!-- Downward arrow -->
    <div class="down-arrow">⬇️</div>
    <!-- Real Vue button -->
    <button @click="$emit('start-tracking')" class="real-btn">Get Started</button>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about animate">
    <div class="icon">💡</div>
      <h2>Why HABITUAL?</h2>
      <p>We help you turn small steps into big wins. Track your habits, stay motivated, and grow every day.</p>
    </section>

    <!-- Features Section -->
   <section id="features" class="features animate">
  <h2>Features</h2>
  <div class="feature-grid">
    <div class="feature-card">✅ Add and track habits easily</div>
    <div class="feature-card">📊 Visualize progress with charts</div>
    <div class="feature-card">🏆 Compete on leaderboards</div>
    <div class="feature-card">🌱 Build consistency and growth</div>
  </div>
    </section>

    <!-- Motivation Sections -->
    <section id="motivation1" class="motivation animate">
      <div class="icon">🌱</div>
      <h2>Do it every day</h2>
      <p>Consistency is the secret. Every small step repeated daily builds the habits that shape your future.</p>
    </section>

    <section id="motivation2" class="motivation animate">
      <div class="icon">🔗</div>
      <h2>Don’t break the chain</h2>
      <p>Each day you add to your streak makes quitting harder. Protect your chain and watch your discipline grow.</p>
    </section>

    <section id="motivation3" class="motivation animate">
      <div class="icon">👁️</div>
      <h2>Visualize your progress</h2>
      <p>Seeing your wins fuels motivation. Track your journey and celebrate how far you’ve come.</p>
    </section>

    <!-- Call-to-Action Section -->
    <section id="cta" class="cta animate">
      <h2>Ready to start your journey?</h2>
      <button @click="$emit('start-tracking')" class="real-btn">Get Started Now</button>
    </section>
  </div>
</template>

<script setup>
import { onMounted } from 'vue'
import logo from '../assets/my-logo.png'
import heroBg from '../assets/welcome-1.png'   // background image
import heroBtn from '../assets/welcome-hero.png' // ✅ button image

const emit = defineEmits(['start-tracking'])

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible')
      }
    })
  }, { threshold: 0.2 })

  document.querySelectorAll('.animate').forEach(section => {
    observer.observe(section)
  })
})
</script>

<style scoped>
:global(html), :global(body) {
  height: 150%;
  margin: 0;
  padding: 0;
}
body {
  margin-top: 70px; /* pushes content down so navbar is visible */
}


.welcome {
  min-height: 100vh;
  width: 100%;
  background: linear-gradient(135deg, #00c6ff, #0072ff, #43cea2, #185a9d);
  background-size: cover;
  background-repeat: no-repeat;
  background-attachment: fixed;
  animation: gradientShift 12s ease infinite;
  color: #fff;
}
@keyframes gradientShift {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* Logo box */
.logo-box {
  position: fixed;
  top: 20px;
  left: 20px;
  background: rgba(0,0,0,0.4);
  padding: 8px 12px;
  border-radius: 8px;
  z-index: 1000;
}
.logo-fixed {
  width: 60px;
}

/* Hero button image */
.hero-btn {
  width: 200px;
  cursor: pointer;
  transition: transform 0.2s ease;
}
.hero-btn:hover {
  transform: scale(1.05);
}

.down-arrow {
  font-size: 2em;
  margin: 15px 0;
  animation: bounce 1.5s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(8px); }
}

.real-btn {
  padding: 14px 28px;
  font-size: 1.1em;
  background: #ff9800;
  color: white;
  border: none;
  border-radius: 30px;
  cursor: pointer;
  box-shadow: 0 6px 12px rgba(0,0,0,0.2);
  transition: transform 0.2s ease, background 0.3s ease;
}
.real-btn:hover {
  background: #e68900;
  transform: scale(1.05);
}


/* Hero Section */
.hero {
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  min-height: 100vh;
  background-size: cover;
  background-position: center;
  position: relative;
}
.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.4);
}
.hero-content {
  max-width: 600px;
  position: relative;
  color: #fff;
}
.hero h1 {
  font-size: 2.5em;
  margin-bottom: 10px;
}
.hero p {
  font-size: 1.3em;
  margin-bottom: 20px;
}
.hero button {
  padding: 14px 28px;
  font-size: 1.1em;
  background: #ff9800;
  color: white;
  border: none;
  border-radius: 30px;
  cursor: pointer;
  box-shadow: 0 6px 12px rgba(0,0,0,0.2);
  transition: transform 0.2s ease, background 0.3s ease;
}
.hero button:hover {
  background: #e68900;
  transform: scale(1.05);
}

/* About Section */
.about {
  margin: 60px auto;
  max-width: 700px;
  text-align: center;
  background: rgba(255, 255, 255, 0.1); /* translucent card look */
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 6px 12px rgba(0,0,0,0.2);
  color: #fff;
}

.about .icon {
  font-size: 2.5em;
  margin-bottom: 10px;
  color: #ffeb3b; /* bright accent for the icon */
}

.about h2 {
  font-size: 2em;
  margin-bottom: 15px;
  color: #ffeb3b; /* highlight heading */
}

.about p {
  font-size: 1.2em;
  line-height: 1.6;
}


.feature-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}
.feature-card {
  background: rgba(255,255,255,0.1);
  padding: 15px;
  border-radius: 10px;
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}
.motivation {
  margin: 40px auto;
  max-width: 600px;
  text-align: center;
  background: rgba(255,255,255,0.1);
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 6px 12px rgba(0,0,0,0.2);
}
.motivation .icon {
  font-size: 2.5em;
  margin-bottom: 10px;
}
.cta {
  margin: 60px auto;
  max-width: 600px;
  text-align: center;
  background: linear-gradient(135deg, #ff9800, #f57c00);
  padding: 30px;
  border-radius: 12px;
  color: #fff;
}
.cta button {
  background: #fff;
  color: #f57c00;
  font-weight: bold;
}
.cta button:hover {
  background: #ffe0b2;
}









</style>
