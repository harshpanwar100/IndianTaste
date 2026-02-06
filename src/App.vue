<script setup>
import { ref } from 'vue'
import Home from './pages/Home.vue'
import Navbar from './components/Navbar.vue'
import MenuModal from './components/MenuModal.vue'

const isMenuOpen = ref(false)

const openMenu = () => {
  isMenuOpen.value = true
}
</script>

<template>
  <Navbar @open-menu="openMenu" />
  <Home />
  <MenuModal :is-open="isMenuOpen" @close="isMenuOpen = false" />
</template>

<style>
html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  padding: 0;
  overflow-x: hidden;
}
</style>

