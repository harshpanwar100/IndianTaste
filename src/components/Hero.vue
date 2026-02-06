<script setup>
const scrollToMenu = () => {
  const menuSection = document.querySelector('#menu')
  if (menuSection) {
    menuSection.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <section class="hero">
    <div class="hero-overlay"></div>
    <div class="hero-content">
      <h1 class="hero-title">Authentic Flavour</h1>
      <button class="hero-button" @click="scrollToMenu">Explore Menu</button>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 80vh;
  width: 100%;
  background-image: url('../assets/hero.png');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 1;
}

.hero-content {
  position: relative;
  z-index: 2;
  text-align: center;
  padding: 2rem;
}

.hero-title {
  font-family: 'Palatino Linotype', 'Book Antiqua', Palatino, 'Times New Roman', serif;
  font-size: 4rem;
  font-weight: 400;
  color: #ffffff;
  letter-spacing: 8px;
  text-transform: uppercase;
  margin-bottom: 2.5rem;
  text-shadow: 2px 2px 10px rgba(0, 0, 0, 0.3);
  animation: fadeInUp 1s ease-out;
}

.hero-button {
  font-family: 'Palatino Linotype', 'Book Antiqua', Palatino, serif;
  font-size: 1rem;
  font-weight: 400;
  color: #ffffff;
  padding: 1rem 3rem;
  border: 2px solid rgba(255, 255, 255, 0.6);
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  text-transform: uppercase;
  letter-spacing: 3px;
  cursor: pointer;
  transition: all 0.4s ease;
  animation: fadeInUp 1s ease-out 0.3s both;
}

.hero-button:hover {
  background: rgba(255, 255, 255, 0.2);
  border-color: rgba(255, 255, 255, 0.9);
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 768px) {
  .hero {
    min-height: 80vh;
    margin-top: 60px;
  }

  .hero-title {
    font-size: 2.5rem;
    letter-spacing: 4px;
  }

  .hero-button {
    padding: 0.875rem 2.5rem;
    font-size: 0.9rem;
    letter-spacing: 2px;
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 1.8rem;
    letter-spacing: 3px;
  }

  .hero-button {
    padding: 0.75rem 2rem;
    font-size: 0.85rem;
  }
}
</style>
