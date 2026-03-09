<script setup>
import { RouterLink } from 'vue-router'
import { ref } from 'vue'
import PageHeader from '@/components/PageHeader.vue'
import Footer from '@/components/Footer.vue'
import WorksCard from '@/components/WorksCard.vue';

const currentNewsletter = ref('Winter2024');
</script>

<template>
    <PageHeader />
    <main>
        <BCard :img-src ="`${baseDir}images/${fixtures[currentNewsletter].img}`" img-start img-height="300px":title= "`${fixtures[currentNewsletter].name}`" style="padding: 2vw; display: flex; flex-direction: row;">
    <p>{{ fixtures[currentNewsletter].blurb }}</p>
            <!-- Text from https://prisonerexpress.org/wp-content/uploads/2024/04/Winter-24-PE-News-LC-edits-final-draft-1.pdf -->
            <BButton v-b-modal.modal-tall> View More </BButton>
            <BModal id="modal-tall" title="Current Newsletter" hide-footer="true">
            {{ fixtures[currentNewsletter].intro }}
            </BModal>
        </BCard>

        <h2>Artwork</h2>
        <div class="Works d-flex flex-row flex-nowrap overflow auto">
            <div v-for="work in fixtures[currentNewsletter].works" :key="work.name">
                <div v-if="work.type === 'artwork'" >
                    <WorksCard :Title="work.name" :imgSrc="work.img" :imgAlt="work.name + ' Artwork'" :Tag="work.type" :author="work.author" />
                </div>
            </div>
        </div>

        <h2>Journals</h2>
        <div class="Works d-flex flex-row flex-nowrap overflow-auto">
            <div v-for="work in fixtures[currentNewsletter].works" :key="work.name">
                <div v-if="work.type === `journals`">
                    <WorksCard :Title="work.name" :imgSrc="work.img" :imgAlt="work.name + ' Journal'" :Tag="work.type" :author="work.author" />
                </div>
            </div>
        </div>

        <h2>Poems</h2>
        <div class="Works d-flex flex-row flex-nowrap overflow-auto">
            <div v-for="work in fixtures[currentNewsletter].works" :key="work.name">
                <div v-if="work.type === 'poems'">
                    <WorksCard :Title="work.name" :imgSrc="work.img" :imgAlt="work.name + ' Poem'" :Tag="work.type" :author="work.author" />
                </div>
            </div>
        </div>

        <h2>Essays</h2>
        <div class="Works d-flex flex-row flex-nowrap overflow-auto">
            <div v-for="work in fixtures[currentNewsletter].works" :key="work.name">
                <div v-if="work.type === 'essays'">
                    <WorksCard :Title="work.name" :imgSrc="work.img" :imgAlt="work.name + ' Essay'" :Tag="work.type" :author="work.author" />
                </div>
            </div>
        </div>
    </main>

    <Footer />
</template>

<style scoped>
    h2 {
        padding-left: 1vw;
        margin-top: 2vw;
        margin-left: 1vw;
        font-variant: small-caps;
        font-weight: 600;
        text-decoration: underline;
        text-decoration-color: #d93;
    }

    .Works {
        padding-left: 2vw;
    }

    main {
        margin-bottom: 10vw;
    }
</style>