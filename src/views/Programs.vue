<script setup>
import { RouterLink, RouterView } from 'vue-router';
import PageHeader from '@/components/PageHeader.vue';
import Footer from '@/components/Footer.vue';
import ProgramsCard from '@/components/ProgramsCard.vue'; 

const newprogramFixtures = {
  "art-knows": {
    route: "art-knows",
    name: "Art Knows",
    description: "Explore art from an analysis perspective!",
    intro: "Welcome to ARTknows! In this edition we are going to explore the art of couples. There have been famous couples in all walks of life throughout history; political couples such as Cleopatra and Julius Caesar (or was it Mark Anthony, or both?) or singing couples such as Tina and Ike Turner. How about visual fine art couples?",
    author: "Treacy",
    pdfUrl: "art-knows-program.pdf"
  },
  "app-design": {
    id: "app-design",
    name: "App Design",
    description: "Learn best practices to design, web-based and native desktop apps.",
    author: "Lyss",
    intro: "No prior design experience required! This packet focuses on the creative design process of app creation. We will cover the life cycle of the human-centered design process, from user research (learning about your audience) to design (exploring design solutions) and prototyping (creating interactive prototypes of your design).",
    pdfUrl: "app-design-program.pdf"

  },
  "chess": {
    id: "chess",
    name: "Chess",
    description: "Learn the basics and background on this mind-challenging sport and some fun tips and tricks!",
    author: "Raheem",
    intro: "New to chess or a seasoned expert? No matter what background you have, this chess packet will satisfy your interest in the sport. In this packet, you will review the basics and special moves, read about historic tournaments and players, and practice with some chess challenges.",
    pdfUrl: "chess-program.pdf"
  },
  "meditation": {
    id: "meditation",
    name: "Meditation and Spirituality",
    description: "Learn various practices in meditation, its benefits, advice, a list of resources, and more.",
    author: "Tara",
    intro: "This packet contains information about various practices in meditation, its benefits, advice, a list of resources, and more. Begin or continue your journey to soothe and sharpen your mind in new ways.",
    pdfUrl: "meditation-program.pdf"

  },
  "journal": {
    id: "journal",
    name: "Journal Starter",
    description: "Get motivation and guidelines for how to start your own journal and begin this reflection and writing process!",
    author: "Grace",
    intro: "Welcome all future and current writers! Our journal project’s goal is to provide you with a space for your thoughts and your voice, to allow you to be heard. Reflecting on your day, week, year, or past can give your mind an outlet to think and process thoughts and feelings you might otherwise have spinning and spiraling in your mind. This packet provides motivation and guidelines for how to start your own journal to begin this reflection and writing process.",
    pdfUrl: "journal-program.pdf"
  },
  "rattle-poetry": {
    id: "rattle-poetry",
    name: "Rattle Poetry",
    description: "Read and share your creative and unique poetry pieces.",
    author: "Tim",
    intro: "Since PE began, PE members have been making and sharing poetry. Two summers ago, Samantha, a student worker, was working on a book club project. She showed it to her mom. As it happens, her poet mother had a chapbook published by Rattle. Elizabeth [her mom] provided a description on how to write a chapbook and we sent it out with the poetry book. She received 48 chapbooks submissions back, written by PE members, and was taken with their work. With her help, we have been able to publish some of those poems in this summer edition of Rattle.",
    pdfUrl: "rattle-poetry-program.pdf"
  },
  "philosophy": {
    id: "philosophy",
    name: "Philosophy",
    description: "Come with us through a historical tour of the development of some of the world's philosophical thought.",
    author: "Gary",
    intro: "Trying to make sense of this world, and especially trying to understand spiritual and emotional well-being while faced with all the challenges of life has left man scratching his head and pondering. This program leads you through a historical tour of the development of some of this philosophical thought. It also contains exercises and questions to help you process the nuanced materials. For those curious about philosophy, this packet provides a great start.",
    pdfUrl: "philosophy-program.pdf"
  },
  "spanish": {
    id: "spanish",
    name: "Let’s Learn Spanish!",
    description: "Pick up an essential second language!",
    author: "Hope",
    intro: "This program was created by Hope, a former PE student worker who has now graduated and is attending law school. There was so much interest from many of you in learning Spanish that we have brought back this program. Everything you read is written by Hope except this short intro. We now have an advanced Spanish packet as well, and will offer that in our next cycle. If you, too, would like to pick up an essential second language, regardless of your background, begin this program!",
    pdfUrl: "spanish-program.pdf"
  },
};
const oldprogramFixtures = {
  "computer-science": {
    id: "computer-science",
    name: "Computer Science Concepts",
    description: "Gain an introduction to fundamental programming skills in computer science (CS).",
    author: "Anna",
    intro: "CS is so much more than computers, cubicles, and the huge blocks of code we see in movies – it means creating fashion technology, technologies to help disabled people and underserved communities, technologies to connect people around the globe like health professionals or to build communities that wouldn’t have existed previously, and more. CS means having the power to create something.",
    pdfUrl: "computer-science-program.pdf"
  },
  "trauma": {
    id: "trauma",
    name: "What is Trauma?",
    description: "Learn about the different forms of trauma and how to help yourself and others who have experienced it.",
    author: "Ryan",
    intro: "Learn about the different forms of trauma and how to help yourself and others who have experienced it.",
    pdfUrl: "trauma-program.pdf"

  },
  "cooking": {
    id: "cooking",
    name: "Meals, Sides, and Sauces",
    description: "Join us at our metaphorical table by reading others' and sharing your recipes.",
    author: "Amber",
    intro: "Sharing food is often seen as a symbol of kinship and connection. Join us at our metaphorical table by reading and sharing your recipes.",
    pdfUrl: "cooking-program.pdf"

  },
  "buddhist-meditation": {
    id: "buddhist-meditation",
    name: "Buddhist Meditation",
    description: "Get a more expanded view of the connectedness of all beings and find balance and harmony.",
    author: "Tara",
    intro: "There is a special connection that awakens for beings in spiritual community. Beings who help us awaken are precious, and our heart and soul know this intuitively and open. We may even feel love for someone in our sangha- or be feeling love for me. This is beautiful but this has nothing to do with romantic love. Nothing. Romantic love is filled with changing emotions, illusions, hopes and fears and entanglement. This is not what our spiritual connection is about. The whole point of our spiritual journey, if you’re sincerely on it, is to see through the entanglements of the mind, and to find what is pure, peaceful and unchanging within you. ",
    pdfUrl: "buddhist-meditation-program.pdf"

  },
  "exploring-the-ocean": {
    id: "exploring-the-ocean",
    name: "Exploring the Ocean",
    description: "Explore the ocean’s origins, and the many problems it’s facing",
    author: "Laura",
    intro: "The ocean is incredibly important to our lives, and has some connection to our daily lives in some way. In this packet, Laura will explain the ocean’s origins, its different layers, how it shrinks and grows in different areas, how it’s tied to our climate, our economy, and the many problems it’s facing.",
    pdfUrl: "exploring-the-ocean-program.pdf"
  },
  "songwriting": {
    id: "songwriting",
    name: "Songwriting",
    description: "Learn some tools to help you hone the craft of songwriting!",
    author: "Kathy",
    intro: "Kathy will share with you some of the tools that have helped her to hone the craft of songwriting! This will help you to push the limits of your creativity and imagination……things which are, perhaps, limitless. Also, find some tips on finding and honoring your own unique voice (not singing voice, but way of expressing concepts which is also called voice.) The act of creation is spiritual development. Let words pass through you and feel the power of that!",
    pdfUrl: "songwriting-program.pdf"
  }
};
</script>


<template>
  <PageHeader />

  <main>
    <h2>Programs</h2>
    <p class="subtitle">Learn Something New!</p>

    <h4>Current Programs</h4>

    <div>
      <div class="card-row d-flex flex-row flex-nowrap overflow-auto">
        <div v-for="program in newprogramFixtures" :key="program.name">
          <ProgramsCard :name="program.name" :description="program.description" :link="program.id" 
          :pdfUrl="program.pdfUrl" :author="program.author" :class="{ 'card': true }" />
        </div>
      </div>
    </div>

    <h4>Past Programs</h4>
    <div class="card-row d-flex flex-row flex-nowrap overflow-auto">
      <div v-for="program in oldprogramFixtures" :key="program.name">
        <ProgramsCard :name="program.name" :description="program.description" :link="program.id" 
        :pdfUrl="program.pdfUrl" :author="program.author" :class="{ 'card': true}" />
      </div>
    </div>
  </main>

  <Footer />
</template>

<style scoped>
  h2 {
    color: #d93;
  }

  h4 {
    margin-top: 3vw;
    font-variant: small-caps;
    font-weight: 600;
    text-decoration: underline;
    text-decoration-color: #d93;
  }

  .subtitle {
    font-size: 16px;
    font-weight: 300;
    font-style: italic;
    padding-top: 10px;
  }

  main {
    margin-top: 2vw;
    margin-bottom: 10vw;
    padding-left: 2vw;
  }

  .card {
    max-width: 230px;
    min-height: 250px;
    flex: 1;
  }
</style>