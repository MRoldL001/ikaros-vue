<template>
  <AuthPage
    v-if="!isAuthenticated"
    @authenticated="handleAuthenticated"
  />
  <ChatPage
    v-else
    :user="currentUser"
    @logout="handleLogout"
  />
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import axios from 'axios'
import AuthPage from './components/AuthPage.vue'
import ChatPage from './components/ChatPage.vue'

axios.defaults.baseURL = 'http://localhost:8080'

const currentUser = ref(null)
const isAuthenticated = computed(() => Boolean(currentUser.value?.id))

const removeCookie = (name) => {
  document.cookie = `${name}=;expires=Thu, 01 Jan 1970 00:00:00 GMT;path=/`
}

const persistUser = (user) => {
  currentUser.value = user
  localStorage.setItem('ikarosUser', JSON.stringify(user))
}

const clearPersistedUser = () => {
  currentUser.value = null
  localStorage.removeItem('ikarosUser')
}

const handleAuthenticated = (user) => {
  persistUser(user)
}

const handleLogout = () => {
  clearPersistedUser()
  removeCookie('currentSessionId')
}

onMounted(() => {
  try {
    const savedUser = localStorage.getItem('ikarosUser')
    if (!savedUser) return

    currentUser.value = JSON.parse(savedUser)
  } catch (e) {
    clearPersistedUser()
  }
})
</script>

<style>
@font-face {
  font-family: 'freescpt';
  src: url('/fonts/FREESCPT.TTF') format('truetype');
  font-style: normal;
  font-display: swap;
}

html,
body,
#app {
  margin: 0;
  padding: 0;
  min-height: 100%;
  font-family: sans-serif;
}
</style>
