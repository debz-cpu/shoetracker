<script setup>
import { RouterLink } from 'vue-router'
</script>

<template>
  <header>
    <img src="@/assets/logo.svg" alt="Shoe Tracker Logo" width="50" height="50" />
    <h1>Shoe Tracker</h1>
    <nav>
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/product">Product First</RouterLink>
      <RouterLink to="/location">Location First</RouterLink>
      <RouterLink to="/orders">Orders</RouterLink>
    </nav>
  </header>
</template>
