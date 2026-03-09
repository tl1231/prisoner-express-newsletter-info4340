<script setup>
import { defineProps } from 'vue'
defineProps(['Title', 'imgSrc', 'imgAlt', 'Tag', 'author'])
</script>

<template>
  <BCard style="width: 25vw; height: auto; margin: 1vw;">
    <img :src="`${baseDir}images/${imgSrc}`" :alt="{imgAlt}" class="img-crop" />
    <div class="card-text">
      <h3>{{ Title }}</h3>
      <h5>{{ author }}</h5>
      <b-button variant="warning" :to="{ path: '/work/' + author + '/'+ Title + '/' + imgSrc}">Read More</b-button>
    </div>
  </BCard>
</template>

<style scoped>
  .img-crop {
    width: 20vw;
    height: 20vw;
    object-fit: cover;
  }

  h5 {
    font-style: italic;
    font-weight: 100;
  }

  .card-text {
    margin-left: 1vw;
    margin-top: 2vw;
    margin-bottom: 1vw;
  }
</style>