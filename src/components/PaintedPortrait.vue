<script setup>
import { ref } from 'vue'
import myself from './images/myself.jpeg'

defineProps({
  src: { type: String, required: true },
  alt: { type: String, default: '' },
})

// Unique ids so several portraits on one page don't share a mask
const uid = `pp-${Math.random().toString(36).slice(2, 8)}`
const touched = ref(false)

// Loaded bristle strokes sweeping left to right and back, like a brush filling the canvas
const strokes = Array.from({ length: 8 }, (_, i) => {
  const y = 24 + i * 63
  const wobble = i % 2 ? -1 : 1
  const d =
    i % 2
      ? `M 430 ${y + 6 * wobble} Q 300 ${y - 22 * wobble} 200 ${y + 4} T -30 ${y - 6 * wobble}`
      : `M -30 ${y + 6 * wobble} Q 100 ${y - 22 * wobble} 200 ${y + 4} T 430 ${y - 6 * wobble}`
  return { d, width: 84 + (i % 3) * 8, delay: (i * 0.42).toFixed(2) }
})
</script>

<template>
  <div class="painted" :class="{ touched }" @touchstart.passive="touched = !touched">
    <img class="base" :src="src" :alt="alt" />
    <svg class="overlay" viewBox="0 0 400 500" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
      <defs>
        <filter :id="`${uid}-bristle`" x="-10%" y="-10%" width="120%" height="120%">
          <feTurbulence type="fractalNoise" baseFrequency="0.9 0.035" numOctaves="3" seed="8" result="n" />
          <feDisplacementMap in="SourceGraphic" in2="n" scale="22" />
        </filter>
        <mask :id="`${uid}-mask`" maskUnits="userSpaceOnUse" x="0" y="0" width="400" height="500">
          <g :filter="`url(#${uid}-bristle)`" fill="none" stroke="#fff" stroke-linecap="round">
            <path v-for="(s, i) in strokes" :key="i" class="stroke" :d="s.d" :stroke-width="s.width" pathLength="1"
              :style="{ '--delay': s.delay + 's' }" />
          </g>
        </mask>
      </defs>
      <image :href="myself" x="0" y="0" width="400" height="500" preserveAspectRatio="xMidYMid slice"
        :mask="`url(#${uid}-mask)`" />
    </svg>
  </div>
</template>

<style scoped>
.painted {
  position: relative;
  display: block;
  box-shadow: inset 0 0 0 3px rgba(0, 0, 0, 0.45);
}

.base {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 5;
  object-fit: cover;
}

.overlay {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.stroke {
  stroke-dasharray: 1 2;
  stroke-dashoffset: 1.05;
  transition: stroke-dashoffset 0.35s ease-in;
}

/* Painting in: one slow stroke after another. Painting out: quick wipe. */
.painted:hover .stroke,
.painted.touched .stroke {
  stroke-dashoffset: 0;
  transition: stroke-dashoffset 0.9s cubic-bezier(0.45, 0.05, 0.4, 1) var(--delay);
}

@media (prefers-reduced-motion: reduce) {
  .painted:hover .stroke,
  .painted.touched .stroke {
    transition-duration: 0.2s;
    transition-delay: 0s;
  }
}
</style>
