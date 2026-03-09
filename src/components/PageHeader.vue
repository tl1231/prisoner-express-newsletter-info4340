<template> 
    <header class="sticky">
        <div class="header-content">
            <h1>Prisoner Express</h1>
        </div>
    </header>

</template>

<style scoped>

  h1 {
    font-variant: small-caps;
  }

  .sticky {
    position: sticky;
    top: 0;
    background-color: #d93;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    padding: 20px 30px;
    width: 100%;
    z-index: 1000;
  }

  .header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  BFormInput {
    flex-grow: 1;
    max-width: 400px;
  }

</style>
