<script setup>
import { RouterLink, RouterView } from 'vue-router'
import PageHeader from '@/components/PageHeader.vue';
import Footer from '@/components/Footer.vue';
</script>

<template>
  <PageHeader />

  <header>
    <h2>More Information</h2>
  </header>

  <main>
    <div class="text-section">
      <h4>About Us</h4>
      <!-- Source: Prisoner Express News Winter 2024 PDF (page 56) https://prisonerexpress.org/wp-content/uploads/2024/04/Winter-24-PE-News-LC-edits-final-draft-1.pdf -->
      <div>
        <p>Prisoner Express promotes rehabilitation by providing information, education, and opportunities for creative self-expression to incarcerated individuals throughout the United States</p>
        <p><em>Subscriptions are free to prisoners.</em></p>
        <p>Prisoner Express is funded by the Durland Alternatives Library, a project partner of the Center for Transformative Action. Additional support comes from the Cornell Public Service Center and the Office of Academic Diversity Initiative. A grant from the Sonya Staff Foundation has enabled Prisoner Express to expand the size of this newsletter and the scope of our programs</p>
      </div>
    </div>

    <div class="text-section">
      <h4>Send us your work</h4>
      <p>Prisoner Express is a program of the Durland Alternatives Library. Submit your work to be featured in the newsletter to this address:</p>
      <p class="address">CTA / Durland Alternatives Library<br/>
        Prisoner Express<br/>
        PO Box #6556<br/>
        Ithaca, NY 14851<br/>
      </p>
    </div>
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
  }

  header {
      padding: 20px 30px;
  }

  main {
    margin-left: 2vw;
    margin-bottom: 10vw;
  }

  .address {
    font-style: italic;
  }

  .text-section {
    display: flex;
    flex-direction: column;
    gap: 16px;
    margin-bottom: 24px;
  }
  /* @media (min-width: 1024px) {
    .about {
      min-height: 100vh;
      display: flex;
      align-items: center;
    }
  } */
</style>
