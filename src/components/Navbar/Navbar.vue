<script>
import { ref } from 'vue'
const currentView = ref(null)
const options = [
  { name: 'Home', route: '/' },
  { name: 'About', route: '/about' },
]
</script>

<template>
  <nav class="flex flex-row p2 text-white bg-slate-700 w-screen h-1/5">
    <h1 class="font-roboto text-xl m-2">Nathan Shaw</h1>
  </nav>
</template>
