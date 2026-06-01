<template>
  <div>
    <h3>{{ title }}</h3>
    <div v-for="(dog, index) in dogs" :key="index">  <!--dog это URL картинки, index – номер от 0 до 4.-->
      <img :src="dog" style="width:200px; height:150px; object-fit: cover;">  <!--подставляет URL в тег img-->
      <p>Собака {{ index + 1 }}</p>
    </div>
  </div>
</template>

<script>
export default {
  props: ['title'],
  data() {
    return { dogs: [] }
  },
  async mounted() {
    const requests = Array(5).fill().map(() => fetch('https://dog.ceo/api/breeds/image/random').then(res => res.json()));
    const results = await Promise.all(requests);
    this.dogs = results.map(r => r.message);  //Извлекаем только URL картинок
  }
}
</script>