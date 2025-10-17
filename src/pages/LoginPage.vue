<template>
  <div class="row justify-content-center mt-5 pt-4">
    <div class="col-md-5">
      <div class="card border-0 shadow-lg rounded-3 login-card">
        <div class="card-body p-5">
          <div class="text-center mb-4">
            <h1 class="h3 fw-bold mb-2 text-purple">Sign in</h1>
            <p class="text-muted">Welcome back to your account</p>
          </div>
          <form @submit.prevent="onSubmit">
            <div class="mb-4">
              <label class="form-label fw-semibold">Username</label>
              <input 
                v-model.trim="username" 
                type="text" 
                class="form-control rounded-pill border-0 bg-light login-form-control" 
                placeholder="kminchelle" 
                required 
                style="padding: 12px;"
              />
            </div>
            <div class="mb-4">
              <label class="form-label fw-semibold">Password</label>
              <input 
                v-model.trim="password" 
                type="password" 
                class="form-control rounded-pill border-0 bg-light login-form-control" 
                placeholder="0lelplR" 
                required 
                style="padding: 12px;"
              />
            </div>
            <button 
              class="btn w-100 rounded-pill text-white fw-semibold border-0 login-btn py-3" 
              :disabled="loading"
            >
              <span v-if="loading" class="spinner-border spinner-border-sm me-2"></span>Login
            </button>
            <p v-if="error" class="text-danger mt-3 text-center">{{ error }}</p>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import http from '@/api/http'
const username = ref(''); const password = ref(''); const loading = ref(false); const error = ref('');
const auth = useAuthStore(); const router = useRouter(); const route = useRoute();

async function onSubmit(){
  error.value = ''; loading.value = true
  try {
    const { data } = await http.post('/auth/login', { username: username.value, password: password.value })
    // DummyJSON returns token & many user fields in one object
    const user = {
      id: data.id,
      username: data.username,
      email: data.email,
      name: [data.firstName, data.lastName].filter(Boolean).join(' ')
    }
    auth.setAuth({ token: data.token, user })
    router.push(route.query.redirect || '/dashboard')
  } catch (e) { error.value = 'Invalid credentials or server error.' }
  finally { loading.value = false }
}
</script>