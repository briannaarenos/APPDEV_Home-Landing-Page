<template>
  <nav class="navbar navbar-expand-lg navbar-light bg-white shadow-sm">
    <div class="container">
      <RouterLink class="navbar-brand fw-bold" to="/">
        <span class="gradient-text">My App</span>
      </RouterLink>
      <div class="collapse navbar-collapse show">
        <ul class="navbar-nav me-auto">
          <li class="nav-item">
            <RouterLink class="nav-link fw-semibold nav-link-custom" to="/">Home</RouterLink>
          </li>
          <li v-if="isAuthenticated" class="nav-item">
            <RouterLink class="nav-link fw-semibold nav-link-custom" to="/dashboard">Dashboard</RouterLink>
          </li>
        </ul>

        <ul class="navbar-nav ms-auto">
          <li v-if="!isAuthenticated" class="nav-item">
            <RouterLink class="btn btn-outline-primary rounded-pill me-2 fw-semibold px-4" to="/login">Login</RouterLink>
          </li>
          <li v-else class="nav-item">
            <button class="btn btn-outline-secondary btn-sm rounded-pill fw-semibold px-3" @click="logout">Logout</button>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import { storeToRefs } from 'pinia'

const auth = useAuthStore()
const { isAuthenticated } = storeToRefs(auth)
const router = useRouter()

function logout() {
  auth.clearAuth()
  router.push('/')
}
</script>