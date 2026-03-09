<script setup>
import { RouterLink, RouterView } from 'vue-router';
import PageHeader from '@/components/PageHeader.vue';
import Footer from '@/components/Footer.vue';
import NewsletterCard from '@/components/NewsletterCard.vue'

</script>

<template>
  <PageHeader />
  <main>
    <header>
      <h2>Newsletters</h2>
    </header>

    <div class="row mb-3 mx-auto">
      <div class="b-container col-md-6" v-for="newsies in fixtures">
        <NewsletterCard :theTitle="newsies.name" :imgSrc="newsies.img" :reference="newsies.id" class="newsletter-card" />
      </div>
    </div>
  </main>

  <Footer class="mt-4" />
</template>

<style scoped>
  h2 {
    color: #d93;
  }

  header {
    padding: 20px 30px;
  }

  .b-container {
    margin-bottom: 3vw;
  }

  main {
    margin-bottom: 10vw;
  }

  .newsletter-card {
    height: 100%;
  }
  
</style>