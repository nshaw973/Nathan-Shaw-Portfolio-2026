<script setup>
import Navbar from './components/Navbar/Navbar.vue'
import { RouterView } from 'vue-router'
</script>

<template>
  <div class="min-h-svh flex flex-col overflow-hidden bg-space-indigo-950">
    <Navbar />
    <div class="flex grow ml-12">
      <RouterView class="w-10/12 mx-auto shadow" />
    </div>
  </div>
</template>
