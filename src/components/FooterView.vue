<template>
    <footer class="footer-main">
        <SwirlSky :seed="5" :animate="false" class="footer-sky" />
        <div class="footer-inner">
            <div class="footer-brand">
                <p class="footer-name">Mikkel Bech</p>
                <p class="footer-note">Painter, photographer &amp; web designer.<br>Made by hand, brushstroke by brushstroke.</p>
            </div>

            <nav class="footer-nav" aria-label="Footer">
                <router-link class="drip" to="/">Home</router-link>
                <router-link class="drip" to="/about">About</router-link>
                <router-link class="drip" to="/projects">Web</router-link>
                <router-link class="drip" to="/artworks">Gallery</router-link>
                <router-link class="drip" to="/paint">Sketchpad</router-link>
                <router-link class="drip" to="/contact">Contact</router-link>
            </nav>

            <div class="footer-side">
                <a href="https://www.linkedin.com/in/mikkel-bech-mmd/" target="_blank" rel="noopener noreferrer"
                    class="footer-linkedin drip">
                    <img src="../components/images/linkdin.svg" width="24" height="24" alt="">
                    LinkedIn
                </a>
            </div>
        </div>
        <p class="footer-copy">&copy; 2026 Mikkel Bech. All rights reserved.</p>
    </footer>
</template>

<script setup>
import SwirlSky from './SwirlSky.vue'
</script>

<style scoped>
.footer-main {
    position: relative;
    margin-top: 5rem;
    overflow: hidden;
    color: var(--canvas);
    background: var(--night);
    border-top: 2px solid var(--ochre);
}

.footer-main::after {
    content: '';
    position: absolute;
    inset: 0;
    background: rgba(5, 6, 8, 0.65);
    pointer-events: none;
}

.footer-inner,
.footer-copy {
    position: relative;
    z-index: 1;
}

.footer-inner {
    max-width: 1180px;
    margin: 0 auto;
    padding: 3rem 1.5rem 1.5rem;
    display: grid;
    grid-template-columns: 1.3fr 1fr 1fr;
    gap: 2rem;
}

.footer-name {
    font-family: var(--font-display);
    font-weight: 800;
    font-size: 2rem;
    color: var(--cadmium);
    margin: 0;
}

.footer-note {
    font-family: var(--font-hand);
    font-size: 1.4rem;
    line-height: 1.2;
    margin: 0.4rem 0 0;
}

.footer-nav {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem 0.6rem;
    align-content: flex-start;
}

.footer-nav a,
.footer-linkedin {
    --k: 0.8;
    padding: 0.15rem 0.5rem;
    font-family: var(--font-display);
    font-size: 1.1rem;
    color: var(--canvas);
    text-decoration: none;
    transition: color 0.2s;
}

/* The blood is the hover effect here (see .drip in main.css) */
.footer-nav a:hover,
.footer-linkedin:hover {
    color: var(--canvas);
}

.footer-side {
    display: flex;
    flex-direction: column;
    gap: 0.8rem;
    align-items: flex-start;
}

.footer-linkedin {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
}

.footer-linkedin img {
    filter: invert(1);
}

.footer-copy {
    margin: 0;
    padding: 0 1.5rem 1.5rem;
    text-align: center;
    font-size: 0.85rem;
    opacity: 0.75;
}

@media (max-width: 760px) {
    .footer-inner {
        grid-template-columns: 1fr;
        text-align: center;
    }

    .footer-nav,
    .footer-side {
        justify-content: center;
        align-items: center;
    }
}
</style>
