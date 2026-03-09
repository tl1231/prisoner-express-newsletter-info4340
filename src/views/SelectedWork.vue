<script>
  import { RouterLink } from 'vue-router';
  import PageHeader from '@/components/PageHeader.vue';
  import Footer from '@/components/Footer.vue';

  export default {
    computed: {
      workName() {
        return this.$route.params.id;
      },
      author() {
        return this.$route.params.author;
      },
      imageSource() {
        return this.$route.params.img;
      }
    }
  };
</script>

<template>
  <PageHeader />

  <main>
    <b-button @click="$router.go(-1)" variant="warning" class="back-button">< Back </b-button>
    <div class="work-content">
      <div class="header-style">
        <h1>{{  workName  }}</h1>
        <p class="author">By {{ author }}</p>
      </div>
      <img :src="`${baseDir}images/${imageSource}`" style="width: 60vw; height: auto;"/>
    </div>
  </main>

  <Footer />

</template>

<style scoped>
  
  .back-button {
    margin-top: 2vw;
    margin-left: 1vw;
    font-weight: 500;
    text-transform: uppercase;
  }

  .work-content {
    margin-top: 3vw;
    margin-left: 3vw;
  }

  h1 {
    text-transform: uppercase;
  }

  .author {
    font-style: italic;
    font-weight: 300;
    text-decoration: none;
  }

  .header-style {
    border-bottom: 2px solid orange;
    margin-right: 2vw;
    margin-bottom: 2vw;
  }

  main {
    margin-bottom: 10vw;
  }
</style>