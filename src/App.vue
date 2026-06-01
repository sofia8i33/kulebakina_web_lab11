<script setup>
import Myheader from './components/Myheader.vue'
import Myfooter from './components/Myfooter.vue'
</script>

<template>
  <div class="min-h-screen flex flex-col">
    <Myheader />
    
    <nav class="flex gap-4 p-4 bg-gray-100">
      <router-link to="/">Главная</router-link>
      <router-link to="/gallery">Галерея</router-link>
      <router-link to="/about">О нас</router-link>
      <router-link to="/contact">Контакты</router-link>
    </nav>

    <main class="flex-1 p-4">
      <router-view />
    </main>

    <Myfooter />
  </div>
</template>

<style>
/* Дополнительные стили */
</style>