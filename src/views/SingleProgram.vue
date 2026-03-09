<script>
  import { useRouter } from 'vue-router';
  import { RouterLink } from 'vue-router';
  import { ref } from 'vue';
  import PageHeader from '@/components/PageHeader.vue';
  import Footer from '@/components/Footer.vue';

  const modal = ref(false);
  const route = useRouter();

  export default {
    computed: {
      pdf() {
        return this.$route.params.pdfUrl;
      }
    }
  };
</script>

<template>

  <PageHeader />

  <main>
    <div class="overview">
      <b-button :to="{ path: '/programs'}" variant="warning" class="back-button">< All Programs</b-button>
    </div>
    <embed class="pdf-preview" style="width: 90vw; height: 100vh" :src="`${baseDir}pdfs/${pdf}`" />
  </main>

  <Footer />
</template>

<style scoped>
  h2 {
    color: #d93;
  }

  h4 {
    font-variant: small-caps;
    font-weight: 600;
    text-decoration: underline;
    text-decoration-color: #d93;
    margin-top: 3vw;
  }

  .author {
    font-style: italic;
  }

  .intro {
    margin-top: 2vw;
  }

  embed {
    margin-left: 5vw;
  }

  .overview {
    margin: 2vw;
    margin-top: 3vw;
    margin-bottom: 3vw;
  }

  .title-author {
    margin-top: 2vw;
  }

  .pdf-preview {
    display: flex;
    justify-content: center;
  }

  main {
    margin-bottom: 10vw;
  }
</style>