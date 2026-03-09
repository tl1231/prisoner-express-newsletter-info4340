<script>
  export default {
    props: {
      name: {
        type: String,
        required: true,
      },
      img: {
        type: String,
        default: "",
      },
      description: {
        type: String, 
        required: true,
      },
      route: {
        type: String,
        required: true,
      },
      link: {
        type: String,
        default: "#",
      },
      pdfUrl: {
        type: String,
        default: ""},
      author: {
        type: String,
        default: "",}
      },
    };
</script>

<template>
  <BCard class="program-card" :title="name">
    <div class="card-content">
      <BCardText class="card-text">
        {{ description }}
      </BCardText>

      <div class="card-actions">
        <BButton :to="{ path: '/programs/' + pdfUrl}" variant="warning">View More</BButton>
      </div>
    </div>
  </BCard>
</template>

<style scoped>
  .program-card {
    width: 25vw;
    height: auto;
    margin: 1vw;
    display: flex;
    flex-direction: column;
    min-height: 250px;
  }

  .card-content {
    display: flex;
    flex-direction: column;
    flex: 1;
  }

  .card-actions {
    margin-top: auto;
  }
</style>