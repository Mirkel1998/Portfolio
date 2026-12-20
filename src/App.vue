<script setup>
import { RouterLink, RouterView } from 'vue-router'
import FooterView from './components/FooterView.vue';

</script>


<script setup>

</script>

<template>
  <header>
    <router-link to="/">
      <img alt="Vue logo" class="logo" src="@/assets/logo.png" width="50" height="50" />
    </router-link>

    <div class="wrapper">

      <nav class="text-pinkyWhite">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
        <RouterLink to="/projects">Projects</RouterLink>
        <RouterLink to="/artworks">Artworks</RouterLink>
      </nav>
    </div>
  </header>

  <main>
    <!-- Turning to the next page of the notebook -->
    <RouterView v-slot="{ Component, route }">
      <Transition name="page" mode="out-in" @enter="setupReveal">
        <div :key="route.path" class="page">
          <component :is="Component" />
        </div>
      </Transition>
    </RouterView>
  </main>
  <FooterView />
  <AmbientLayer />
</template>

<style scoped>
header {
  line-height: 1.5;
  max-height: 100vh;
  background-color: var(--color-black)
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

nav {
  font-size: 12px;
  text-align: center;
  margin-top: 2rem;
}

nav a.router-link-exact-active {
  color: var(--color-purpleRain);
}

/* Dark text would vanish once the blood covers the pale swipe */
nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  nav.nav-open {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }

  nav {
    text-align: left;
    margin-left: -1rem;
    font-size: 1rem;

    padding: 1rem 0;
    margin-top: 1rem;
  }
}

@media (max-width: 768px) {
  .menu-toggle {
    display: inline-flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }

  nav {
    display: none;
    flex-direction: column;
    gap: 0.5rem;
    margin-top: 0;
  }

  nav.nav-open {
    display: flex;
  }

  nav a {
    border-left: 0;
  }
}
</style>
