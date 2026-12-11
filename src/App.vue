<script setup>
import { RouterView } from 'vue-router'
</script>

<template>
  <nav>
    <RouterLink to="/">home</RouterLink>
    <RouterLink to="/product">Product First</RouterLink>
    <RouterLink to="/location">Location First</RouterLink>
    <RouterLink to="/orders">order list</RouterLink>
  </nav>

  <RouterView />
</template>
