<script>
</script>

<template>
    <footer class="sticky">
        <nav>
            <ul>
                <li><BButton variant="light" :to="{ path: '/'}">Home</BButton></li>
                <li><BButton variant="light" :to="{ path: '/newsletters'}">Newsletters</BButton></li>
                <li><BButton variant="light" :to="{ path: '/programs'}">Programs</BButton></li>
                <li><BButton variant="light" :to="{ path: '/more'}">More</BButton></li>
            </ul>
        </nav>
    </footer>
</template>

<style scoped>
.sticky {
    position: fixed;
    margin-top: 160px;
    left: 0;
    bottom: 0;
    width: 100%;
    background-color: white;
    box-shadow: 0 -2px 5px rgba(0,0,0,0.1);
    z-index: 1000;
    padding-top: 24px;
    padding-bottom: 24px;
}

nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    justify-content: space-around;
}

nav ul li {
    padding: 10px 20px;
}

/* Media query for narrow screen */
@media (max-width: 768px) {
    nav ul {
        justify-content: space-between;
    }

     nav ul li {
        padding: 4px 4px;
    }

    BButton {
        font-size: 0.7rem;
    }
}
</style>
