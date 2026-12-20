<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const enabled = ref(false)
const lampRef = ref(null)
const eyesRef = ref(null)

let raf = 0
let last = 0
const rand = (min, max) => min + Math.random() * (max - min)

const mouse = { x: -9999, y: -9999, seen: false }
const lamp = { x: 0, y: 0 }

// A pair of eyes that opens near the page edge, watches the cursor, blinks and closes
const eyes = { t: -1, next: rand(12, 25), life: 5.2 }

const onMove = (e) => {
  mouse.x = e.clientX
  mouse.y = e.clientY
  mouse.seen = true
}

const updateEyes = (dt) => {
  const el = eyesRef.value
  if (eyes.t < 0) {
    eyes.next -= dt
    if (eyes.next > 0) return
    const left = Math.random() < 0.5
    el.style.left = `${left ? rand(2, 9) : rand(88, 95)}%`
    el.style.top = `${rand(15, 85)}%`
    eyes.t = 0
  }

  eyes.t += dt
  const t = eyes.t
  let o = 0
  if (t < 1.4) o = t / 1.4
  else if (t < eyes.life - 1.2) o = 1
  else o = Math.max(0, (eyes.life - t) / 1.2)

  // One slow blink mid-way
  const blink = t > 2.6 && t < 2.85 ? 0.08 : 1

  if (mouse.seen) {
    const r = el.getBoundingClientRect()
    const ax = mouse.x - (r.left + r.width / 2)
    const ay = mouse.y - (r.top + r.height / 2)
    const len = Math.hypot(ax, ay) || 1
    el.style.setProperty('--px', `${(ax / len) * 2.2}px`)
    el.style.setProperty('--py', `${(ay / len) * 1.4}px`)
  }

  el.style.opacity = (o * 0.55).toFixed(3)
  el.style.transform = `scaleY(${blink})`

  if (t >= eyes.life) {
    eyes.t = -1
    eyes.next = rand(20, 45)
    el.style.opacity = '0'
  }
}

const updateLamp = () => {
  if (!mouse.seen) return
  lamp.x += (mouse.x - lamp.x) * 0.08
  lamp.y += (mouse.y - lamp.y) * 0.08
  lampRef.value.style.opacity = '1'
  lampRef.value.style.setProperty('--lx', `${lamp.x}px`)
  lampRef.value.style.setProperty('--ly', `${lamp.y}px`)
}

const frame = (ts) => {
  const dt = Math.min(0.05, (ts - last) / 1000 || 0.016)
  last = ts
  updateEyes(dt)
  updateLamp()
  raf = requestAnimationFrame(frame)
}

onMounted(() => {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
  enabled.value = true
  const finePointer = window.matchMedia('(hover: hover) and (pointer: fine)').matches
  if (finePointer) window.addEventListener('mousemove', onMove, { passive: true })
  // Wait for the template to render before the first frame
  requestAnimationFrame((ts) => {
    last = ts
    raf = requestAnimationFrame(frame)
  })
})

onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  window.removeEventListener('mousemove', onMove)
})
</script>

<template>
  <div v-if="enabled" class="ambient" aria-hidden="true">
    <div ref="lampRef" class="lamp"></div>

    <div ref="eyesRef" class="eyes">
      <svg viewBox="0 0 44 16" width="34" height="12">
        <path d="M1 8 C8 -1 16 -1 21 8 C16 17 8 17 1 8 Z" class="eye-white" />
        <path d="M23 8 C28 -1 36 -1 43 8 C36 17 28 17 23 8 Z" class="eye-white" />
        <circle class="pupil" cx="11" cy="8" r="3" />
        <circle class="pupil" cx="33" cy="8" r="3" />
      </svg>
    </div>
  </div>
</template>

<style scoped>
.ambient {
  position: fixed;
  inset: 0;
  z-index: 15;
  pointer-events: none;
  overflow: hidden;
}

/* A faint lantern glow that trails behind the cursor */
.lamp {
  position: absolute;
  inset: 0;
  opacity: 0;
  mix-blend-mode: screen;
  background: radial-gradient(circle 280px at var(--lx, 50%) var(--ly, 50%), rgba(169, 184, 162, 0.08), transparent 70%);
}

.eyes {
  position: absolute;
  opacity: 0;
  filter: drop-shadow(0 0 6px rgba(169, 184, 162, 0.7));
  will-change: opacity, transform;
}

.eyes svg {
  display: block;
}

.eye-white {
  fill: #c9d3c2;
}

.pupil {
  fill: #07080b;
  transform: translate(var(--px, 0), var(--py, 0));
}
</style>
