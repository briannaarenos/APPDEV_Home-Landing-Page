<template>
  <div>
    <Navbar />
    <RouterView />
  </div>
</template>

<script setup>
import Navbar from './components/Navbar.vue'
import '@/assets/main.css'
</script>