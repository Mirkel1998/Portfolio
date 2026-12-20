<script setup>
import { VueperSlides, VueperSlide } from 'vueperslides'
import 'vueperslides/dist/vueperslides.css'

import web_plastic_1 from '../components/images/webPlastic1.jpg'
import web_plastic_2 from '../components/images/webPlastic2.jpg'
import web_plastic_3 from '../components/images/webPlastic3.jpg'
import web_maison_1 from '../components/images/webMaison1.jpg'
import web_maison_2 from '../components/images/webMaison2.jpg'
import web_laser_1 from '../components/images/webLaser1.jpg'
import web_laser_2 from '../components/images/webLaser2.jpg'
import web_games_1 from '../components/images/webGames1.jpg'
import web_games_2 from '../components/images/webGames2.jpg'

const projects = [
  {
    title: 'Semester exam',
    slides: [web_plastic_1, web_plastic_2, web_plastic_3],
    details: [
      ['Duration', '5 weeks'],
      ['Period', 'November - December 2024'],
      ['Team', '4 members'],
      ['My role', 'Concept design, brand design, graphic design, UX research, website front-end development'],
      ['Methods', 'Desk research, survey, interviews, user personas, empathy/affinity/journey maps'],
      ['Tools', 'Photoshop, Illustrator, InDesign, Figma, HTML, CSS, Github'],
    ],
  },
  {
    title: 'Design and time management',
    slides: [web_maison_1, web_maison_2],
    details: [
      ['Duration', '1 week'],
      ['Period', 'September 2024'],
      ['Team', '3 members'],
      ['My role', 'UI/UX design, logo design'],
      ['Methods', 'Research, wireframing, prototyping, usability testing, WBS'],
      ['Tools', 'Figma, Illustrator, Photoshop, Notion'],
    ],
  },
  {
    title: 'Lasergame Center Oksbøl',
    slides: [web_laser_1, web_laser_2],
    link: 'https://lasergamecenter.dk/',
    details: [
      ['Project', 'Website for a real laser game center in West Jutland'],
      ['Languages', 'Danish, English and German'],
      ['My role', 'UI/UX design, front-end development, responsive layout'],
      ['Methods', 'Client brief, wireframing, prototyping, responsive testing'],
      ['Tools', 'Figma, Nuxt / Vue, HTML, CSS, Github'],
    ],
  },
  {
    title: 'Mini Games Hub',
    slides: [web_games_1, web_games_2],
    link: 'https://avj-exam-project-2025.web.app/',
    details: [
      ['Project', 'Exam project: a hub of playable browser mini games'],
      ['Features', 'Ping Pong, Rock Paper Scissors, Star Wars Quiz, Avoid the Enemy, Flappy Box, Space Shooter'],
      ['My role', 'Front-end development, game logic, UI design'],
      ['Methods', 'Leaderboards, user login, responsive layout'],
      ['Tools', 'JavaScript, HTML, CSS, Firebase'],
    ],
  },
]
</script>

<template>
  <section class="projects">
    <header class="projects-head">
      <h1 class="brush-title">Web &amp; design</h1>
      <p class="hand">sketches, prototypes and finished pieces</p>
    </header>

    <div class="page-wrap">
      <article v-for="(project, index) in projects" :key="project.title" class="project" :class="{ flip: index % 2 }">
        <div class="framed project-gallery">
          <vueper-slides class="project-slider" fixed-height="420px" :bullets="true" :arrows="true">
            <vueper-slide v-for="(image, i) in project.slides" :key="i" :image="image" />
          </vueper-slides>
        </div>

        <div class="paper project-info">
          <p class="hand">No. {{ index + 1 }}</p>
          <h2>{{ project.title }}</h2>
          <dl>
            <template v-for="[label, value] in project.details" :key="label">
              <dt>{{ label }}</dt>
              <dd>{{ value }}</dd>
            </template>
          </dl>
          <a v-if="project.link" :href="project.link" target="_blank" rel="noopener noreferrer" class="paint-btn">
            Visit the live site
          </a>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.projects-head {
  text-align: center;
  padding: 3.5rem 1rem 3rem;
}

.projects-head .hand {
  display: block;
  margin-top: 1rem;
}

.project {
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 3rem;
  align-items: center;
  margin-bottom: 5rem;
}

.project.flip .project-gallery {
  order: 2;
}

.project-gallery {
  transform: rotate(-1deg);
}

.project.flip .project-gallery {
  transform: rotate(1deg);
}

.project-info h2 {
  font-size: 2rem;
  color: var(--heading);
  margin-bottom: 1rem;
}

dl {
  margin: 0;
  display: grid;
  grid-template-columns: max-content 1fr;
  gap: 0.5rem 1.2rem;
  font-size: 0.98rem;
  line-height: 1.5;
}

.project-info .paint-btn {
  margin-top: 1.4rem;
}

dt {
  font-family: var(--font-hand);
  font-size: 1.35rem;
  color: var(--burnt);
  line-height: 1.2;
}

dd {
  margin: 0;
}

.project-slider {
  background: var(--night-deep);
}

.project-slider :deep(.vueperslides__arrow) {
  color: var(--cadmium);
  filter: drop-shadow(0 0 3px var(--night-deep)) drop-shadow(0 0 2px var(--night-deep));
}

.project-slider :deep(.vueperslides__bullet .default) {
  background: rgba(217, 214, 204, 0.6);
  box-shadow: 0 0 0 1px var(--night-deep);
}

.project-slider :deep(.vueperslides__bullet--active .default) {
  background: var(--cadmium);
}

@media (max-width: 860px) {
  .project {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .project.flip .project-gallery {
    order: 0;
  }
}
</style>
