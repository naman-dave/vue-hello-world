<template>
  <div class="app">
    <h1>{{ message }}</h1>
    <p>Welcome to Vue.js!</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const message = ref('Hello, World!')
</script>

<style scoped>
.app {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  text-align: center;
}

h1 {
  font-size: 3rem;
  margin: 0 0 1rem 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

p {
  font-size: 1.5rem;
  margin: 0;
  opacity: 0.9;
}
</style>

