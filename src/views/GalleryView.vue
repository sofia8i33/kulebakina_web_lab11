<template>
  <div>
    <h1 class="text-2xl font-semibold mb-4">Галерея фотографий</h1>
    <!-- Используем уже готовый компонент Mycomponent и передаём пропс -->
    <Mycomponent title="Фотографии с сервера" />
  </div>
</template>

<script setup>
import Mycomponent from '../components/Mycomponent.vue'
</script>