<script setup>
import { defineProps } from 'vue'
defineProps(['theTitle', 'imgSrc', 'reference'])
import { RouterLink } from 'vue-router'
</script>

<template>
  <!-- Thumbnail Images from Prisoner Express website: https://prisonerexpress.org/category/newsletter -->
   <BCard :img-src="`${baseDir}images/${imgSrc}`" :title="`${theTitle}`">
    <b-button variant="warning" :to="{ path: '/newsletter/' + reference}">Read More</b-button>
   </BCard>
</template>