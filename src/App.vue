<script setup>
import { nextTick, onBeforeUnmount, onMounted, ref } from 'vue'
import { RouterLink, RouterView, useRouter } from 'vue-router'
import FooterView from './components/FooterView.vue'
import SwirlSky from './components/SwirlSky.vue'
import AmbientLayer from './components/AmbientLayer.vue'

const isMenuOpen = ref(false)
const router = useRouter()

// Content is laid onto the page like notes in a notebook as it nears the screen. It happens once,
// quickly, and starts a little before the element is visible so nobody waits for anything.
const REVEAL_SELECTOR = '.paper, .piece, .project, .studio-head, .portrait'
let revealObserver = null

const setupReveal = async () => {
  revealObserver?.disconnect()
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  await nextTick()
  // Lazy-loaded views need a moment to paint their DOM
  setTimeout(() => {
    revealObserver = new IntersectionObserver(
      (entries) => {
        entries.forEach(({ target, isIntersecting }) => {
          if (!isIntersecting) return
          const tilt = (Math.random() < 0.5 ? -1 : 1) * (1.2 + Math.random() * 1.2)
          target.style.setProperty('--r', `${tilt.toFixed(2)}deg`)
          target.classList.remove('reveal')
          target.classList.add('emerge')
          revealObserver.unobserve(target)
        })
      },
      { rootMargin: '0px 0px -8% 0px' },
    )
    document.querySelectorAll(REVEAL_SELECTOR).forEach((el) => {
      el.classList.remove('emerge')
      el.classList.add('reveal')
      revealObserver.observe(el)
    })
  }, 60)
}

// Page changes are handled by the Transition hook; this covers the first load
onMounted(() => router.isReady().then(setupReveal))
onBeforeUnmount(() => revealObserver?.disconnect())

const links = [
  { to: '/', label: 'Home' },
  { to: '/about', label: 'About' },
  { to: '/projects', label: 'Web' },
  { to: '/artworks', label: 'Gallery' },
  { to: '/paint', label: 'Sketchpad' },
  { to: '/contact', label: 'Contact' },
]
</script>

<template>
  <!-- Shared filters: roughen edges so shapes look dragged by a brush, not cut by a computer -->
  <svg class="svg-defs" width="0" height="0" aria-hidden="true" focusable="false">
    <defs>
      <filter id="rough" x="-5%" y="-20%" width="110%" height="140%">
        <feTurbulence type="fractalNoise" baseFrequency="0.035 0.18" numOctaves="3" seed="4" result="noise" />
        <feDisplacementMap in="SourceGraphic" in2="noise" scale="9" xChannelSelector="R" yChannelSelector="G" />
      </filter>
    </defs>
  </svg>

  <header class="site-header">
    <SwirlSky :seed="21" :animate="false" class="header-sky" />
    <div class="header-inner">
      <RouterLink to="/" class="brand" @click="isMenuOpen = false">
        <img alt="" class="brand-avatar" src="@/components/images/logo-mb.svg" width="52" height="52" />
        <span class="brand-name">Mikkel <em>Bech</em></span>
      </RouterLink>

      <button type="button" class="menu-toggle" :aria-expanded="isMenuOpen" aria-controls="primary-nav"
        @click="isMenuOpen = !isMenuOpen">
        <span class="menu-icon"></span>
        <span class="menu-icon"></span>
        <span class="menu-icon"></span>
        <span class="sr-only">Toggle navigation</span>
      </button>

      <nav id="primary-nav" :class="{ 'nav-open': isMenuOpen }" aria-label="Primary">
        <RouterLink v-for="link in links" :key="link.to" :to="link.to" class="drip" @click="isMenuOpen = false">
          <span>{{ link.label }}</span>
        </RouterLink>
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
.svg-defs {
  position: absolute;
  pointer-events: none;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 20;
  overflow: hidden;
  background: var(--night);
  border-bottom: 2px solid var(--ochre);
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.6);
}

.site-header::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(5, 6, 8, 0.2), rgba(5, 6, 8, 0.6));
  pointer-events: none;
}

.header-inner {
  position: relative;
  z-index: 1;
  max-width: 1180px;
  margin: 0 auto;
  padding: 0.8rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  text-decoration: none;
  color: var(--canvas);
}

.brand-avatar {
  width: 52px;
  height: 52px;
  transform: rotate(-4deg);
  filter: drop-shadow(2px 3px 0 rgba(0, 0, 0, 0.7)) grayscale(0.6) contrast(1.1);
}

.brand-name {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.6rem;
  text-shadow: 2px 2px 0 var(--night-deep);
}

.brand-name em {
  color: var(--cadmium);
}

/* Page turn: the old page slips away to the left, the next one settles in from the right */
.page-leave-active {
  transition: opacity 0.15s ease, translate 0.15s ease;
}

.page-enter-active {
  transition: opacity 0.35s ease-out, translate 0.35s cubic-bezier(0.22, 0.8, 0.25, 1), rotate 0.35s ease-out;
}

.page-leave-to {
  opacity: 0;
  translate: -22px 0;
}

.page-enter-from {
  opacity: 0;
  translate: 28px 0;
  rotate: 0.4deg;
}

@media (prefers-reduced-motion: reduce) {
  .page-leave-active,
  .page-enter-active {
    transition: none;
  }
}

nav {
  display: flex;
  gap: 0.4rem;
}

nav a {
  --k: 0.8;
  position: relative;
  z-index: 0;
  padding: 0.4rem 1rem;
  font-family: var(--font-display);
  font-weight: 600;
  font-size: 1.05rem;
  color: var(--canvas);
  text-decoration: none;
  text-shadow: 1px 1px 0 var(--night-deep);
  transition: color 0.2s;
}

/* The current page is marked with a pale brush swipe; hovering any link makes it bleed (see .drip) */
nav a::before {
  content: '';
  position: absolute;
  inset: 12% 0 6% 0;
  z-index: -1;
  background: var(--cadmium);
  filter: url(#rough);
  transform: rotate(-2deg) scaleX(0);
  transform-origin: left center;
  transition: transform 0.3s ease;
}

nav a.router-link-exact-active {
  color: var(--night-deep);
  text-shadow: none;
}

nav a.router-link-exact-active::before {
  transform: rotate(-2deg) scaleX(1);
}

/* Dark text would vanish once the blood covers the pale swipe */
nav a.router-link-exact-active:hover {
  color: var(--canvas);
  transition: color 0.4s ease 0.8s;
}

.menu-toggle {
  display: none;
  background: var(--night-deep);
  border: 3px solid var(--cadmium);
  border-radius: 8px;
  padding: 0.5rem 0.6rem;
  cursor: pointer;
}

.menu-icon {
  display: block;
  width: 24px;
  height: 3px;
  background: var(--cadmium);
  margin: 4px 0;
  border-radius: 2px;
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

@media (max-width: 860px) {
  .menu-toggle {
    display: block;
  }

  nav {
    display: none;
    width: 100%;
    flex-direction: column;
    background: rgba(5, 6, 8, 0.9);
    border-radius: 10px;
    padding: 0.6rem;
  }

  nav.nav-open {
    display: flex;
  }
}
</style>
