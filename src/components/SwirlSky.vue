<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const props = defineProps({
  // 'night' = cold black sky, 'ash' = pale, washed-out sky
  variant: { type: String, default: 'night' },
  animate: { type: Boolean, default: true },
  seed: { type: Number, default: 7 },
})

const canvasRef = ref(null)
let raf = 0
let resizeTimer = 0
let resizeObserver = null

const palettes = {
  night: {
    base: ['#050608', '#0d1116'],
    strokes: ['#0d1116', '#161c23', '#222c35', '#2f3c47', '#3f4f5b', '#58696f', '#101419', '#8a9ba3'],
    glow: ['#a9b8a2', '#c9d3c2', '#e4e8de', '#7f9488'],
    ground: ['#030405', '#080b0d', '#101716', '#050709'],
    accent: '#8c2f39',
    ghost: ['#c25a63', '#78aaa0'],
  },
  ash: {
    base: ['#15181c', '#2a2f33'],
    strokes: ['#1d2125', '#2a3035', '#3a4147', '#4d565c', '#667177', '#8a9499', '#242a2f', '#b4bcbd'],
    glow: ['#d9d6cc', '#c3c9bd', '#e4e8de'],
    ground: ['#0a0c0e', '#14181a', '#1d2325'],
    accent: '#6b2a31',
    ghost: ['#c25a63', '#78aaa0'],
  },
}

// Small deterministic PRNG so the sky looks the same on every load
const makeRandom = (seed) => {
  let s = seed >>> 0
  return () => {
    s = (s + 0x6d2b79f5) >>> 0
    let t = s
    t = Math.imul(t ^ (t >>> 15), t | 1)
    t ^= t + Math.imul(t ^ (t >>> 7), t | 61)
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296
  }
}

const paint = () => {
  cancelAnimationFrame(raf)
  const canvas = canvasRef.value
  if (!canvas || !canvas.parentElement) return

  const rect = canvas.parentElement.getBoundingClientRect()
  const dpr = Math.min(window.devicePixelRatio || 1, 1.5)
  const w = Math.max(1, Math.floor(rect.width))
  const h = Math.max(1, Math.floor(rect.height))
  canvas.width = w * dpr
  canvas.height = h * dpr
  const ctx = canvas.getContext('2d')
  ctx.scale(dpr, dpr)
  ctx.lineCap = 'round'

  const pal = palettes[props.variant] || palettes.night
  const rand = makeRandom(props.seed)
  const pick = (arr) => arr[Math.floor(rand() * arr.length)]

  const grad = ctx.createLinearGradient(0, 0, 0, h)
  grad.addColorStop(0, pal.base[0])
  grad.addColorStop(1, pal.base[1])
  ctx.fillStyle = grad
  ctx.fillRect(0, 0, w, h)

  const unit = Math.min(w, h)
  const horizon = h * 0.84

  // Swirls: big sky whirlpools plus bright star vortices
  const swirls = [
    { x: w * 0.3, y: h * 0.38, r: unit * 0.55, spin: 1, glow: false },
    { x: w * 0.55, y: h * 0.28, r: unit * 0.4, spin: -1, glow: false },
    { x: w * 0.82, y: h * 0.18, r: unit * 0.16, spin: 1, glow: true },
    { x: w * 0.12, y: h * 0.14, r: unit * 0.1, spin: -1, glow: true },
    { x: w * 0.68, y: h * 0.52, r: unit * 0.09, spin: 1, glow: true },
    { x: w * 0.42, y: h * 0.1, r: unit * 0.08, spin: 1, glow: true },
  ]

  // A crack running down the sky: the two halves flow in opposite directions and never agree
  const seamX = (y) => w * 0.62 + Math.sin(y * 0.011) * unit * 0.05 + Math.sin(y * 0.047) * unit * 0.012
  const seamGap = Math.max(8, unit * 0.02)

  const field = (x, y) => {
    const side = x < seamX(y) ? 1 : -1
    let vx = Math.cos(x * 0.006 + y * 0.002) * 1.1 * side
    let vy = Math.sin(x * 0.005) * 0.25 + 0.15
    let glow = 0
    for (const s of swirls) {
      const dx = x - s.x
      const dy = y - s.y
      const d = Math.hypot(dx, dy) + 0.001
      const weight = Math.exp(-((d / s.r) ** 2)) * 1.1
      vx += (-dy / d) * s.spin * side * weight
      vy += (dx / d) * s.spin * side * weight
      if (s.glow) glow = Math.max(glow, Math.exp(-((d / (s.r * 0.75)) ** 2)))
    }
    // High-frequency tremor so the lines never settle into a calm curve
    const tremor = Math.sin(x * 0.045 + y * 0.06) * 0.8 + Math.sin(y * 0.11 - x * 0.03) * 0.5
    return { angle: Math.atan2(vy, vx) + tremor, glow }
  }

  const total = Math.floor((w * h) / (props.variant === 'night' ? 75 : 95))
  const perFrame = props.animate && !window.matchMedia('(prefers-reduced-motion: reduce)').matches
    ? Math.ceil(total / 70)
    : total

  const strokes = []
  for (let i = 0; i < total; i++) {
    const x = rand() * w
    const y = rand() * h
    // Leave the seam bare so the dark underneath shows through
    if (y < horizon && Math.abs(x - seamX(y)) < seamGap) continue
    strokes.push({ x, y, c: rand(), len: 6 + Math.floor(rand() * 10), width: 1.2 + rand() * 2.6 })
  }
  // Dark hill drawn last so it sits in front of the sky
  strokes.sort((a, b) => (a.y > horizon) - (b.y > horizon))

  // A thin, uneven line along the tear, with a faint offset twin
  const drawCrack = () => {
    ctx.lineWidth = 1
    ;[[0, 0.5, pal.glow[0]], [5, 0.2, pal.ghost[0]]].forEach(([shift, alpha, color]) => {
      ctx.strokeStyle = color
      ctx.globalAlpha = alpha
      ctx.beginPath()
      for (let y = 0; y < horizon; y += 4) {
        const jag = (rand() - 0.5) * 5
        ctx.lineTo(seamX(y) + jag + shift, y)
      }
      ctx.stroke()
    })
  }

  let drawn = 0
  const step = () => {
    const end = Math.min(drawn + perFrame, strokes.length)
    for (; drawn < end; drawn++) {
      const s = strokes[drawn]
      let x = s.x
      let y = s.y
      const ground = y > horizon + Math.sin(x * 0.01) * 14
      const { glow } = field(x, y)

      const roll = rand()
      ctx.strokeStyle = ground
        ? pick(pal.ground)
        : glow > 0.35 && s.c < glow ? pick(pal.glow)
        : roll < 0.012 ? pal.accent
        : pick(pal.strokes)
      ctx.globalAlpha = (ground ? 0.95 : 0.7) + rand() * 0.25
      ctx.lineWidth = ground ? s.width * 1.6 : s.width
      ctx.beginPath()
      ctx.moveTo(x, y)
      const path = [[x, y]]
      for (let k = 0; k < s.len; k++) {
        const { angle } = field(x, y)
        const a = ground ? angle * 0.15 + Math.sin(x * 0.02) * 0.3 : angle
        x += Math.cos(a) * 3.2
        y += Math.sin(a) * 3.2
        // A stroke that runs into the seam stops dead
        if (!ground && Math.abs(x - seamX(y)) < seamGap * 0.6) break
        ctx.lineTo(x, y)
        path.push([x, y])
      }
      ctx.stroke()

      // Now and then a faint echo of the stroke, slightly out of place
      if (!ground && rand() < 0.1) {
        const ox = (rand() - 0.5) * 22
        const oy = (rand() - 0.5) * 8
        ctx.strokeStyle = pick(pal.ghost)
        ctx.globalAlpha = 0.16
        ctx.lineWidth = Math.max(1, s.width * 0.7)
        ctx.beginPath()
        path.forEach(([px, py], i) => (i ? ctx.lineTo(px + ox, py + oy) : ctx.moveTo(px + ox, py + oy)))
        ctx.stroke()
      }
    }
    if (drawn < strokes.length) {
      raf = requestAnimationFrame(step)
    } else {
      drawCrack()
    }
  }
  step()
}

const onResize = () => {
  clearTimeout(resizeTimer)
  resizeTimer = setTimeout(paint, 200)
}

onMounted(() => {
  paint()
  resizeObserver = new ResizeObserver(onResize)
  resizeObserver.observe(canvasRef.value.parentElement)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  clearTimeout(resizeTimer)
  resizeObserver?.disconnect()
})
</script>

<template>
  <canvas ref="canvasRef" class="swirl-sky" aria-hidden="true"></canvas>
</template>

<style scoped>
.swirl-sky {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
}
</style>
