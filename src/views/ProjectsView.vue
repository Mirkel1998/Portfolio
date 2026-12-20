<script setup>
import { VueperSlides, VueperSlide } from 'vueperslides'
import 'vueperslides/dist/vueperslides.css'

import { ref } from 'vue'

// Import images for the first carousel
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
  <section class="flex flex-col space-y-12">
    <!-- First Carousel Section -->
    <div class="flex flex-col w-full space-y-6 pb-10 pt-10">
      <div class="w-full">
        <vueper-slides>
          <vueper-slide v-for="(slide, i) in slides1" :key="i" :image="slide.image">
          </vueper-slide>
        </vueper-slides>
      </div>
      <div class="w-full bg-darkGray p-5 text-sm">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-y-4 gap-x-6">
          <div class="text-pinkyWhite">
            <p><span class="font-bold">Project:</span> Semester exam</p>
            <p><span class="font-bold">Duration:</span> 5 weeks</p>
            <p><span class="font-bold">Period:</span> November - December 2024</p>
            <p><span class="font-bold">Team:</span> 4 members</p>
            <p><span class="font-bold">My contribution:</span> Concept design, brand design, graphic design, UX
              research, website front-end development</p>
          </div>
          <div class="text-pinkyWhite">
            <p><span class="font-bold">Methods:</span> Desk research, survey, interviews, user personas,
              empathy/affinity/journey maps</p>
            <p><span class="font-bold">Tools:</span> Photoshop, Illustrator, InDesign, Figma, HTML, CSS, Github</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Second Carousel Section -->
    <div class="flex flex-col w-full space-y-6 pb-10">
      <div class="w-full">
        <vueper-slides>
          <vueper-slide v-for="(slide, i) in slides2" :key="i" :image="slide.image">
          </vueper-slide>
        </vueper-slides>
      </div>
      <div class="w-full bg-darkGray p-5 text-sm">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-y-4 gap-x-6">
          <div class="text-pinkyWhite">
            <p><span class="font-bold">Project:</span> Design and time managment</p>
            <p><span class="font-bold">Duration:</span> 1 week</p>
            <p><span class="font-bold">Period:</span> September 2024</p>
            <p><span class="font-bold">Team:</span> 3 members</p>
            <p><span class="font-bold">My contribution:</span> UI/UX design, logo design,</p>
          </div>
          <div class="text-pinkyWhite">
            <p><span class="font-bold">Methods:</span> Research Wireframing, prototyping, usability testing, WBS,</p>
            <p><span class="font-bold">Tools:</span> Figma, illustrator, photoshop, notion</p>
          </div>
        </div>
        </article>
      </div>

      <div class="neon-corner">
        <a class="neon-corner-link" href="https://avj-exam-project-2025.web.app/" target="_blank"
          rel="noopener noreferrer">
          <span class="neon-avatar-frame">
            <img :src="mini_me_neon" alt="Mini Me" class="neon-avatar" />
          </span>
          <span class="neon-text">psssst i also made som shitty games</span>
        </a>
      </div>
  </section>
</template>



<style></style>
