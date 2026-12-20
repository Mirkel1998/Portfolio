<script setup>
import PaintedPortrait from '../components/PaintedPortrait.vue'
import miniMe from '../components/images/miniMe.jpg'

const groups = [
  { name: 'On the canvas', note: 'paint, ink & pixels', skills: ['Painting', 'Illustration', 'Photoshop', 'Illustrator', 'InDesign', '3D-Printing'] },
  { name: 'Through the lens', note: 'light & motion', skills: ['Camera Operation', 'Drone Operation', 'PhotoEditing', 'VideoEditing', 'Premiere Pro'] },
  { name: 'In the browser', note: 'structure & code', skills: ['HTML', 'CSS', 'JavaScript', 'Vue', 'Figma'] },
]
</script>

<template>
  <section class="about">
    <header class="about-head">
      <h1 class="brush-title">About the artist</h1>
    </header>

    <div class="page-wrap about-grid">
      <aside class="portrait-col">
        <figure class="framed portrait">
          <PaintedPortrait :src="miniMe" alt="Portrait of Mikkel Pedersen" />
        </figure>
        <p class="hand caption">Mikkel Pedersen &mdash; multimedia designer</p>
        <a href="/downloads/cv.pdf" download="Mikkel_CV.pdf" class="paint-btn">Download CV (PDF)</a>
      </aside>

      <div class="text-col">
        <div class="paper">
          <h2>Artist's statement</h2>
          <p>
            Yeah, so, this is me. I like to make stuff &mdash; and I like to make it look nice. Whether it's oil on
            canvas, a photograph, a drone flight at dusk or a website, I'm chasing the same thing: a feeling you can
            see.
          </p>
        </div>

        <div v-for="group in groups" :key="group.name" class="palette">
          <h3>{{ group.name }} <span class="hand">{{ group.note }}</span></h3>
          <ul>
            <li v-for="(skill, i) in group.skills" :key="skill" :style="{ '--tilt': ((i % 3) - 1) * 1.6 + 'deg' }">
              {{ skill }}
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-head {
  text-align: center;
  padding: 3.5rem 1rem 2.5rem;
}

.about-grid {
  display: grid;
  grid-template-columns: 320px 1fr;
  gap: 3.5rem;
  align-items: start;
}

.portrait-col {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  position: sticky;
  top: 7rem;
}

.portrait {
  margin: 0;
  width: 100%;
  transform: rotate(-2deg);
}

.caption {
  text-align: center;
}

.paper h2 {
  font-size: 2rem;
  color: var(--heading);
  margin-bottom: 0.7rem;
}

.palette {
  margin-top: 2.4rem;
}

.palette h3 {
  font-size: 1.7rem;
  color: var(--heading);
  margin-bottom: 0.9rem;
}

.palette h3 .hand {
  font-size: 1.3rem;
  margin-left: 0.5rem;
}

.palette ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
}

/* Each skill is a daub of paint on the palette */
.palette li {
  position: relative;
  z-index: 0;
  padding: 0.5rem 1.2rem;
  font-family: var(--font-display);
  font-weight: 600;
  color: var(--canvas);
  transform: rotate(var(--tilt));
  transition: transform 0.2s;
}

.palette li::before {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  background: var(--ultramarine);
  filter: url(#rough);
  border-radius: 40% 55% 45% 60% / 60% 45% 55% 40%;
}

.palette li:nth-child(3n + 2)::before {
  background: var(--cypress);
}

.palette li:nth-child(3n)::before {
  background: var(--burnt);
}

.palette li:hover {
  transform: rotate(0) scale(1.08);
}

@media (max-width: 860px) {
  .about-grid {
    grid-template-columns: 1fr;
  }

  .portrait-col {
    position: static;
    max-width: 300px;
    margin: 0 auto;
  }
}
</style>
