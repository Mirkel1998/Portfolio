<template>
  <!-- Hero: a sky painted live on canvas -->
  <section class="hero">
    <SwirlSky :seed="7" />
    <div class="hero-shade"></div>
    <div class="hero-content page-wrap">
      <figure class="hero-portrait framed">
        <PaintedPortrait :src="miniMe" alt="Illustrated portrait of Mikkel" />
      </figure>
      <div class="hero-plate">
        <p class="hand">Hello, I'm Mikkel &mdash;</p>
        <h1>Painter, photographer <span>&amp; web designer</span></h1>
        <p class="hero-intro">
          A multimedia design student who paints, photographs, illustrates and builds websites &mdash; all in the
          same studio.
        </p>
        <div class="hero-actions">
          <router-link to="/artworks" class="paint-btn">See the gallery</router-link>
          <router-link to="/projects" class="paint-btn blue">Web projects</router-link>
        </div>
      </div>
    </div>
  </section>

  <!-- About -->
  <section class="page-wrap intro">
    <div class="paper intro-card">
      <p class="hand">a few words from the artist</p>
      <h2>Making things, in every medium</h2>
      <p>
        I'm a multimedia design student at EASV with a passion for anything creative. I love taking photos, painting,
        illustrating and building websites. I enjoy bringing ideas to life and exploring new ways to express myself,
        and I'm always looking for ways to combine creativity with technology.
      </p>
      <router-link to="/about" class="paint-btn">More about me</router-link>
    </div>
  </section>

  <i class="stroke-divider"></i>

  <!-- The studio: three disciplines -->
  <section class="page-wrap studio">
    <header class="studio-head">
      <h2 class="brush-title">The studio</h2>
    </header>

    <article class="piece">
      <router-link to="/artworks" class="worn piece-image painting-frame">
        <img src="../components/images/paintings/painting1.jpeg" alt="Painting by Mikkel Bech" />
      </router-link>
      <div class="piece-text">
        <p class="hand">paint &amp; ink</p>
        <h3>Painting &amp; illustration</h3>
        <p>
          Drawing and painting lets me say what words can't &mdash; to invent new worlds, or simply to play with colour
          and texture. I'm currently working on a 2D platformer built in Unity.
        </p>
        <router-link to="/artworks" class="text-link">Browse paintings &rarr;</router-link>
      </div>
    </article>

    <article class="piece reverse">
      <router-link to="/artworks" class="framed piece-image">
        <img src="../components/images/portfolioFront1.jpg" alt="Photography" />
      </router-link>
      <div class="piece-text">
        <p class="hand">light &amp; moments</p>
        <h3>Photography</h3>
        <p>
          Photography lets me capture moments that might otherwise be forgotten &mdash; freezing time and telling
          stories without words. I love how light, composition and perspective come together into something unique.
        </p>
        <router-link to="/artworks" class="text-link">Browse photographs &rarr;</router-link>
      </div>
    </article>

    <article class="piece">
      <router-link to="/projects" class="framed piece-image">
        <img src="../components/images/webPlastic1.jpg" alt="Web design project No. 1" />
      </router-link>
      <div class="piece-text">
        <p class="hand">pixels &amp; code</p>
        <h3>Web &amp; design</h3>
        <p>
          From UX research and brand design to front-end development with Vue, I treat a website like a composition:
          every colour, line and space is placed on purpose.
        </p>
        <router-link to="/projects" class="text-link">See web projects &rarr;</router-link>
      </div>
    </article>
  </section>

  <!-- Closing call to action on an ashen sky -->
  <section class="closing">
    <SwirlSky variant="ash" :seed="12" :animate="false" />
    <div class="closing-card paper">
      <h2>Want to work together?</h2>
      <p>Commissions, collaborations, or just a hello &mdash; my door is always open.</p>
      <router-link to="/contact" class="paint-btn">Get in touch</router-link>
    </div>
  </section>
</template>

<script setup>
import SwirlSky from '../components/SwirlSky.vue'
import PaintedPortrait from '../components/PaintedPortrait.vue'
import miniMe from '../components/images/miniMe.jpg'
</script>

<style scoped>
.hero {
  position: relative;
  overflow: hidden;
  min-height: min(82vh, 760px);
  display: flex;
  align-items: center;
  border-bottom: 2px solid var(--ochre);
}

.hero-shade {
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 30% 55%, rgba(0, 0, 0, 0.7), transparent 70%);
}

.hero-content {
  position: relative;
  display: grid;
  grid-template-columns: minmax(200px, 320px) 1fr;
  gap: 3rem;
  align-items: center;
  padding-top: 3rem;
  padding-bottom: 3rem;
  width: 100%;
}

.hero-portrait {
  margin: 0;
  transform: rotate(-3deg);
  animation: breathe 9s ease-in-out infinite;
}

@keyframes breathe {
  0%, 100% { transform: rotate(-3deg) translateY(0); }
  50% { transform: rotate(-2.2deg) translateY(-6px); }
}

@media (prefers-reduced-motion: reduce) {
  .hero-portrait {
    animation: none;
  }
}

.hero-plate {
  background: rgba(14, 17, 22, 0.92);
  border: 1px solid rgba(169, 184, 162, 0.15);
  padding: 2rem 2.4rem 2.2rem;
  border-radius: 4px 22px 6px 18px;
  box-shadow: 10px 14px 0 rgba(0, 0, 0, 0.55);
  transform: rotate(0.6deg);
}

.hero-plate h1 {
  font-size: clamp(2.2rem, 5vw, 3.6rem);
  font-weight: 800;
  color: var(--heading);
  margin: 0.2rem 0 0.8rem;
}

.hero-plate h1 span {
  font-style: italic;
  color: var(--burnt);
  display: block;
}

.hero-intro {
  max-width: 34rem;
  margin: 0 0 1.5rem;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.intro {
  margin-top: 4rem;
}

.intro-card {
  max-width: 820px;
  margin: 0 auto;
  text-align: center;
}

.intro-card h2 {
  font-size: clamp(1.8rem, 4vw, 2.6rem);
  color: var(--heading);
  margin: 0.2rem 0 1rem;
}

.intro-card .paint-btn {
  margin-top: 0.8rem;
}

.studio-head {
  text-align: center;
  margin-bottom: 3rem;
}

.piece {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3.5rem;
  align-items: center;
  margin-bottom: 5rem;
}

.piece.reverse .piece-image {
  order: 2;
}

.piece-image {
  display: block;
  transform: rotate(-1.5deg);
  transition: transform 0.35s ease;
}

.piece.reverse .piece-image {
  transform: rotate(1.5deg);
}

.piece-image:hover {
  transform: rotate(0deg) scale(1.02);
}

.piece-image img {
  aspect-ratio: 4 / 3;
  object-fit: cover;
}

.piece-image.painting-frame {
  max-width: 400px;
  width: 100%;
  margin: 0 auto;
}

.piece-image.painting-frame img {
  aspect-ratio: 3 / 4;
}

.piece-image img.contain {
  object-fit: contain;
  background: var(--canvas-deep);
}

.piece-text h3 {
  font-size: clamp(1.8rem, 3.5vw, 2.5rem);
  color: var(--heading);
  margin: 0.2rem 0 0.8rem;
}

.text-link {
  display: inline-block;
  margin-top: 0.6rem;
  font-family: var(--font-display);
  font-weight: 600;
  color: var(--canvas);
  text-decoration: none;
  background: linear-gradient(var(--burnt), var(--burnt)) 0 100% / 100% 3px no-repeat;
  transition: background-size 0.25s, color 0.25s;
}

.text-link:hover {
  background-size: 100% 100%;
  color: var(--night-deep);
}

.closing {
  position: relative;
  overflow: hidden;
  margin-top: 2rem;
  padding: 6rem 1.5rem;
  display: flex;
  justify-content: center;
}

.closing-card {
  position: relative;
  z-index: 1;
  max-width: 600px;
  text-align: center;
  transform: rotate(-1deg);
}

.closing-card h2 {
  font-size: 2.2rem;
  color: var(--heading);
  margin-bottom: 0.6rem;
}

.closing-card .paint-btn {
  margin-top: 0.6rem;
}

@media (max-width: 820px) {
  .hero-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .hero-portrait {
    max-width: 240px;
    margin: 0 auto;
  }

  .piece {
    grid-template-columns: 1fr;
    gap: 1.5rem;
    margin-bottom: 3.5rem;
  }

  .piece.reverse .piece-image {
    order: 0;
  }
}
</style>
