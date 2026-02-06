<script setup>
  import {ref} from 'vue'
  import SignatureDishes from '../components/SignatureDishes.vue'
  import Hero from '../components/Hero.vue'
  import Gal from '../components/Gal.vue'
  import Footer from '../components/Footer.vue'
  const count = 3;
</script>
<template>
  <div>
    <Hero />
    <SignatureDishes />
    <Gal />
    <Footer />
  </div>
</template>
