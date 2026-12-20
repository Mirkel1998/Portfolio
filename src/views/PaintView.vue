<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const canvasRef = ref(null)
const frameRef = ref(null)
const ctx = ref(null)
const isDrawing = ref(false)
<<<<<<< HEAD
const brushSize = ref(16)
const brushColor = ref('#d9d6cc')
=======
const brushSize = ref(8)
const brushColor = ref('#00FFFF')
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
const tool = ref('brush')
const showCursor = ref(false)
const cursorPos = ref({ x: 0, y: 0 })

<<<<<<< HEAD
const backgroundColor = '#14171c'

const colors = [
    { name: 'Bone', value: '#d9d6cc' },
    { name: 'Ash', value: '#8a9ba3' },
    { name: 'Slate', value: '#3a4d5c' },
    { name: 'Lichen', value: '#a9b8a2' },
    { name: 'Dried blood', value: '#8c2f39' },
    { name: 'Rust', value: '#c25a63' },
    { name: 'Moss', value: '#2c4a3a' },
    { name: 'Void', value: '#050608' },
]

let last = null
let bristles = []

// Each bristle keeps a fixed offset across the stroke so the paint leaves parallel streaks
const loadBristles = () => {
    const count = Math.max(3, Math.round(brushSize.value / 2.5))
    bristles = Array.from({ length: count }, (_, i) => ({
        offset: (i / (count - 1) - 0.5) * brushSize.value,
        width: Math.max(1, brushSize.value / count * (0.8 + Math.random() * 0.9)),
        alpha: 0.65 + Math.random() * 0.35,
    }))
}

=======
const backgroundColor = '#07071a'

const colors = [
    '#00FFFF',
    '#FF00FF',
    '#FFFF00',
    '#FF8A00',
    '#6CFF7C',
    '#9B5DE5',
    '#F8F8FF',
    '#1A1A1A',
]

>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
const setCanvasSize = () => {
    const canvas = canvasRef.value
    const frame = frameRef.value
    if (!canvas || !frame) return

<<<<<<< HEAD
    // Keep the existing painting when the window is resized
    const previous = document.createElement('canvas')
    previous.width = canvas.width
    previous.height = canvas.height
    if (canvas.width && canvas.height) previous.getContext('2d').drawImage(canvas, 0, 0)

=======
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
    const rect = frame.getBoundingClientRect()
    canvas.width = Math.max(320, Math.floor(rect.width))
    canvas.height = Math.max(360, Math.floor(rect.height))

    const context = canvas.getContext('2d')
    ctx.value = context
    context.lineJoin = 'round'
    context.lineCap = 'round'
    context.fillStyle = backgroundColor
    context.fillRect(0, 0, canvas.width, canvas.height)
<<<<<<< HEAD
    if (previous.width && previous.height) context.drawImage(previous, 0, 0)
=======
    updateBrush()
}

const updateBrush = () => {
    if (!ctx.value) return
    ctx.value.lineWidth = brushSize.value
    ctx.value.strokeStyle = tool.value === 'eraser' ? backgroundColor : brushColor.value
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
}

const getPoint = (event) => {
    const canvas = canvasRef.value
    const rect = canvas.getBoundingClientRect()
<<<<<<< HEAD
    const source = event.touches && event.touches.length ? event.touches[0] : event
    return { x: source.clientX - rect.left, y: source.clientY - rect.top }
}

const strokeSegment = (from, to) => {
    const c = ctx.value
    if (tool.value === 'eraser') {
        c.globalAlpha = 1
        c.strokeStyle = backgroundColor
        c.lineWidth = brushSize.value * 1.4
        c.beginPath()
        c.moveTo(from.x, from.y)
        c.lineTo(to.x, to.y)
        c.stroke()
        return
    }

    const dx = to.x - from.x
    const dy = to.y - from.y
    const len = Math.hypot(dx, dy) || 1
    const nx = -dy / len
    const ny = dx / len

    c.strokeStyle = brushColor.value
    for (const b of bristles) {
        c.globalAlpha = b.alpha
        c.lineWidth = b.width
        c.beginPath()
        c.moveTo(from.x + nx * b.offset, from.y + ny * b.offset)
        c.lineTo(to.x + nx * b.offset, to.y + ny * b.offset)
        c.stroke()
    }
    c.globalAlpha = 1
=======
    if (event.touches && event.touches.length) {
        return {
            x: event.touches[0].clientX - rect.left,
            y: event.touches[0].clientY - rect.top,
        }
    }

    return {
        x: event.clientX - rect.left,
        y: event.clientY - rect.top,
    }
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
}

const startDrawing = (event) => {
    if (!ctx.value) return
    isDrawing.value = true
<<<<<<< HEAD
    loadBristles()
    last = getPoint(event)
    strokeSegment(last, { x: last.x + 0.01, y: last.y + 0.01 })
}

const stopDrawing = () => {
    isDrawing.value = false
    last = null
=======
    const { x, y } = getPoint(event)
    ctx.value.beginPath()
    ctx.value.moveTo(x, y)
}

const draw = (event) => {
    if (!isDrawing.value || !ctx.value) return
    const { x, y } = getPoint(event)
    ctx.value.lineTo(x, y)
    ctx.value.stroke()
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
}

const handlePointerMove = (event) => {
    if (!canvasRef.value) return
<<<<<<< HEAD
    const point = getPoint(event)
    cursorPos.value = point
    if (isDrawing.value && last) {
        strokeSegment(last, point)
        last = point
=======
    const { x, y } = getPoint(event)
    cursorPos.value = { x, y }
    if (isDrawing.value) {
        draw(event)
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
    }
}

const handlePointerLeave = () => {
    showCursor.value = false
    stopDrawing()
}

const handlePointerEnter = () => {
    showCursor.value = true
}

<<<<<<< HEAD
=======
const stopDrawing = () => {
    if (!ctx.value) return
    isDrawing.value = false
    ctx.value.closePath()
}

>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
const clearCanvas = () => {
    if (!ctx.value || !canvasRef.value) return
    ctx.value.fillStyle = backgroundColor
    ctx.value.fillRect(0, 0, canvasRef.value.width, canvasRef.value.height)
}

const downloadArt = () => {
    if (!canvasRef.value) return
    const link = document.createElement('a')
    link.href = canvasRef.value.toDataURL('image/png')
<<<<<<< HEAD
    link.download = 'my-sketch.png'
    link.click()
}

const brushPreviewStyle = computed(() => {
    const size = tool.value === 'eraser' ? brushSize.value * 1.4 : brushSize.value
    return {
        width: `${size}px`,
        height: `${size}px`,
        left: `${cursorPos.value.x}px`,
        top: `${cursorPos.value.y}px`,
        borderColor: tool.value === 'eraser' ? '#d9d6cc' : brushColor.value,
    }
})

watch(brushSize, loadBristles)

onMounted(() => {
    setCanvasSize()
    loadBristles()
=======
    link.download = 'paint-67.png'
    link.click()
}

const setTool = (nextTool) => {
    tool.value = nextTool
    updateBrush()
}

const brushPreviewStyle = computed(() => ({
    width: `${brushSize.value}px`,
    height: `${brushSize.value}px`,
    left: `${cursorPos.value.x}px`,
    top: `${cursorPos.value.y}px`,
    borderColor: tool.value === 'eraser' ? '#FFFF00' : brushColor.value,
    boxShadow: tool.value === 'eraser'
        ? '0 0 10px rgba(255, 255, 0, 0.8)'
        : `0 0 10px ${brushColor.value}`,
}))

watch([brushSize, brushColor, tool], updateBrush)

onMounted(() => {
    setCanvasSize()
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
    window.addEventListener('resize', setCanvasSize)
})

onBeforeUnmount(() => {
    window.removeEventListener('resize', setCanvasSize)
})
</script>

<template>
<<<<<<< HEAD
    <section class="sketchpad">
        <header class="sketch-head">
            <h1 class="brush-title">The sketchpad</h1>
            <p class="hand">pick up a brush &mdash; go on, make a mark</p>
        </header>

        <div class="page-wrap layout">
            <aside class="tools paper">
                <h2>Palette</h2>

                <div class="tool-row">
                    <button type="button" class="tool-button" :class="{ active: tool === 'brush' }"
                        @click="tool = 'brush'">Brush</button>
                    <button type="button" class="tool-button" :class="{ active: tool === 'eraser' }"
                        @click="tool = 'eraser'">Scrape</button>
                </div>

                <div class="tool-group">
                    <label for="brushSize">Brush size: {{ brushSize }}px</label>
                    <input id="brushSize" v-model.number="brushSize" type="range" min="4" max="48" />
                </div>

                <div class="tool-group">
                    <span class="group-label">Colour</span>
                    <div class="swatch-grid">
                        <button v-for="color in colors" :key="color.value" type="button" class="swatch"
                            :class="{ active: brushColor === color.value }" :style="{ '--swatch': color.value }"
                            :title="color.name" :aria-label="color.name"
                            @click="brushColor = color.value; tool = 'brush'"></button>
                    </div>
                    <div class="color-picker">
                        <input id="customColor" v-model="brushColor" type="color" />
                        <label for="customColor">Mix your own</label>
                    </div>
                </div>

                <div class="tool-actions">
                    <button type="button" class="paint-btn blue" @click="clearCanvas">Clear</button>
                    <button type="button" class="paint-btn" @click="downloadArt">Save</button>
                </div>
            </aside>

            <div class="canvas-col">
                <div class="framed">
                    <div ref="frameRef" class="canvas-frame framed-inner">
                        <canvas ref="canvasRef" class="canvas-area" @mousedown="startDrawing"
                            @mousemove="handlePointerMove" @mouseup="stopDrawing" @mouseleave="handlePointerLeave"
                            @mouseenter="handlePointerEnter" @touchstart.prevent="startDrawing"
                            @touchmove.prevent="handlePointerMove" @touchend="stopDrawing"></canvas>
                        <div v-if="showCursor" class="brush-preview" :style="brushPreviewStyle"></div>
                        <div class="canvas-weave"></div>
                    </div>
                </div>
                <p class="hand hint">Tip: slow strokes, loose wrist.</p>
=======
    <section class="paint-hero">
        <div class="paint-hero__content">
            <h1 class="paint-hero__title">
                // PAINT.67 //
            </h1>
            <p class="paint-hero__subtitle">It's paint, just "slightly" worse.</p>
        </div>
    </section>

    <section class="paint-shell">
        <div class="paint-layout">
            <aside class="paint-tools">
                <div class="tools-card">
                    <h2 class="tools-title">Tools</h2>

                    <div class="tool-row">
                        <button type="button" class="tool-button" :class="{ active: tool === 'brush' }"
                            @click="setTool('brush')">
                            Brush
                        </button>
                        <button type="button" class="tool-button" :class="{ active: tool === 'eraser' }"
                            @click="setTool('eraser')">
                            Eraser
                        </button>
                    </div>

                    <div class="tool-group">
                        <label for="brushSize">Brush Size</label>
                        <input id="brushSize" v-model.number="brushSize" type="range" min="2" max="28" />
                        <p class="tool-readout">{{ brushSize }} px</p>
                    </div>

                    <div class="tool-group">
                        <label>Color</label>
                        <div class="swatch-grid">
                            <button v-for="color in colors" :key="color" type="button" class="swatch"
                                :class="{ active: brushColor === color }" :style="{ '--swatch': color }"
                                @click="brushColor = color"></button>
                        </div>
                        <div class="color-picker">
                            <input id="customColor" v-model="brushColor" type="color" />
                            <label for="customColor" class="color-label">Custom: {{ brushColor }}</label>
                        </div>
                    </div>

                    <div class="tool-actions">
                        <button type="button" class="action-button" @click="clearCanvas">Clear</button>
                        <button type="button" class="action-button accent" @click="downloadArt">Download</button>
                    </div>
                </div>
            </aside>

            <div class="paint-canvas">
                <div ref="frameRef" class="canvas-frame">
                    <canvas ref="canvasRef" class="canvas-area" @mousedown="startDrawing" @mousemove="handlePointerMove"
                        @mouseup="stopDrawing" @mouseleave="handlePointerLeave" @mouseenter="handlePointerEnter"
                        @touchstart.prevent="startDrawing" @touchmove.prevent="handlePointerMove"
                        @touchend="stopDrawing"></canvas>
                    <div v-if="showCursor" class="brush-preview" :style="brushPreviewStyle"></div>
                    <div class="canvas-overlay"></div>
                </div>
                <div class="canvas-hint">Tip: There is no tip, it's paint.</div>
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
            </div>
        </div>
    </section>
</template>

<style scoped>
<<<<<<< HEAD
.sketch-head {
    text-align: center;
    padding: 3.5rem 1rem 2.5rem;
}

.sketch-head .hand {
    display: block;
    margin-top: 1rem;
}

.layout {
    display: grid;
    grid-template-columns: 290px 1fr;
    gap: 2.5rem;
    align-items: start;
}

.tools h2 {
    font-size: 1.7rem;
    color: var(--heading);
    margin-bottom: 1rem;
=======
:global(body) {
    background-color: #07071a;
}

.paint-hero {
    background: radial-gradient(circle at top, rgba(0, 255, 255, 0.2), rgba(0, 0, 51, 0.95) 70%),
        linear-gradient(120deg, rgba(255, 0, 255, 0.2), rgba(0, 255, 255, 0.06));
    border-bottom: 4px solid #00FFFF;
    box-shadow: 0 8px 20px rgba(0, 255, 255, 0.3);
    padding: 3.5rem 1.5rem 3rem;
    text-align: center;
}

.paint-hero__content {
    max-width: 1200px;
    margin: 0 auto;
}

.paint-hero__title {
    font-family: 'Press Start 2P', cursive;
    font-size: clamp(1rem, 3vw, 1.5rem);
    color: #00FFFF;
    text-align: center;
    margin-bottom: 2rem;
    line-height: 1.8;
    text-shadow:
        3px 3px 0px #000033,
        0 0 10px #00FFFF,
        0 0 20px #00FFFF;
    animation: neonFlicker 2s infinite alternate;
}

@keyframes neonFlicker {

    0%,
    19%,
    21%,
    23%,
    25%,
    54%,
    56%,
    100% {
        opacity: 1;
    }

    20%,
    24%,
    55% {
        opacity: 0.8;
    }
}

.paint-hero__subtitle {
    font-family: 'VT323', monospace;
    color: #F8F8FF;
    font-size: 1.2rem;
    text-align: center;
    line-height: 1.6;
}

.paint-shell {
    padding: 3rem 1.5rem 5rem;
}

.paint-layout {
    max-width: 1100px;
    margin: 0 auto;
    display: grid;
    gap: 2rem;
}

@media (min-width: 900px) {
    .paint-layout {
        grid-template-columns: 320px 1fr;
        align-items: start;
    }
}

.tools-card {
    background: #0A0A2A;
    border: 3px solid #FF00FF;
    padding: 2rem;
    box-shadow: 0 0 24px rgba(255, 0, 255, 0.25);
}

.tools-title {
    font-family: 'Press Start 2P', cursive;
    color: #F8F8FF;
    font-size: 0.95rem;
    margin-bottom: 1.5rem;
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
}

.tool-row {
    display: grid;
<<<<<<< HEAD
    grid-template-columns: 1fr 1fr;
    gap: 0.6rem;
    margin-bottom: 1.2rem;
}

.tool-button {
    padding: 0.45rem;
    font-family: var(--font-display);
    font-weight: 600;
    color: var(--canvas);
    background: transparent;
    border: 2px solid var(--ultramarine);
    border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px;
    cursor: pointer;
    transition: background-color 0.2s, color 0.2s;
}

.tool-button.active {
    background: var(--ultramarine);
    color: var(--canvas);
}

.tool-group {
    margin-bottom: 1.3rem;
}

.tool-group label,
.group-label {
    display: block;
    font-family: var(--font-hand);
    font-size: 1.4rem;
    color: var(--burnt);
    line-height: 1.2;
    margin-bottom: 0.3rem;
}

input[type='range'] {
    width: 100%;
    accent-color: var(--ultramarine);
=======
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 0.75rem;
    margin-bottom: 1.5rem;
}

.tool-button {
    background: #000033;
    border: 2px solid #00FFFF;
    color: #F8F8FF;
    padding: 0.6rem 0.8rem;
    font-family: 'Press Start 2P', cursive;
    font-size: 0.65rem;
    text-transform: uppercase;
    cursor: pointer;
    transition: transform 0.1s steps(2), box-shadow 0.1s steps(2);
}

.tool-button.active {
    background: #00FFFF;
    color: #000033;
    box-shadow: 4px 4px 0 rgba(0, 0, 0, 0.7);
    transform: translate(-2px, -2px);
}

.tool-group {
    display: grid;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-family: 'VT323', monospace;
    color: #BBD7FF;
    font-size: 1.1rem;
}

.tool-group input[type='range'] {
    accent-color: #00FFFF;
}

.tool-readout {
    color: #F8F8FF;
    font-size: 1rem;
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
}

.swatch-grid {
    display: grid;
<<<<<<< HEAD
    grid-template-columns: repeat(4, 1fr);
    gap: 0.6rem;
}

.swatch {
    aspect-ratio: 1;
    background: var(--swatch);
    border: 3px solid transparent;
    border-radius: 45% 55% 50% 50% / 55% 45% 55% 45%;
    box-shadow: 2px 3px 5px rgba(0, 0, 0, 0.6);
    cursor: pointer;
    transition: transform 0.15s;
}

.swatch:hover {
    transform: scale(1.12);
}

.swatch.active {
    border-color: var(--canvas);
    transform: scale(1.12);
=======
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 0.5rem;
}

.swatch {
    width: 100%;
    aspect-ratio: 1;
    border: 2px solid #1a1a3e;
    background: var(--swatch);
    cursor: pointer;
    box-shadow: inset 0 0 6px rgba(0, 0, 0, 0.4);
    transition: transform 0.1s steps(2);
}

.swatch.active {
    transform: translate(-2px, -2px);
    border-color: #FFFF00;
    box-shadow: 3px 3px 0 rgba(0, 0, 0, 0.7);
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
}

.color-picker {
    display: flex;
    align-items: center;
<<<<<<< HEAD
    gap: 0.6rem;
    margin-top: 0.8rem;
}

.color-picker input {
    width: 40px;
    height: 32px;
    padding: 0;
    border: 0;
    background: none;
    cursor: pointer;
}

.color-picker label {
    margin: 0;
    font-size: 1.25rem;
}

.tool-actions {
    display: flex;
    gap: 0.8rem;
    flex-wrap: wrap;
}

.tool-actions .paint-btn {
    padding: 0.5rem 1.3rem;
    font-size: 1rem;
=======
    gap: 0.75rem;
    padding-top: 0.5rem;
}

.color-picker input[type='color'] {
    width: 44px;
    height: 44px;
    border: 2px solid #00FFFF;
    background: #000033;
    padding: 2px;
    cursor: pointer;
}

.color-label {
    font-size: 1rem;
    color: #F8F8FF;
}

.tool-actions {
    display: grid;
    gap: 0.75rem;
    margin-top: 1rem;
}

.action-button {
    background: #000033;
    border: 2px solid #00FFFF;
    color: #F8F8FF;
    padding: 0.7rem 1rem;
    font-family: 'Press Start 2P', cursive;
    font-size: 0.7rem;
    text-transform: uppercase;
    cursor: pointer;
    transition: transform 0.1s steps(2), box-shadow 0.1s steps(2);
}

.action-button.accent {
    border-color: #FFFF00;
    color: #FFFF00;
}

.action-button:hover {
    transform: translate(-2px, -2px);
    box-shadow: 4px 4px 0 rgba(0, 0, 0, 0.7);
}

.paint-canvas {
    display: grid;
    gap: 1rem;
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
}

.canvas-frame {
    position: relative;
<<<<<<< HEAD
    width: 100%;
    height: min(66vh, 620px);
    min-height: 360px;
    overflow: hidden;
    cursor: none;
=======
    border: 4px solid #00FFFF;
    background: #07071a;
    box-shadow:
        8px 8px 0 rgba(0, 0, 0, 0.7),
        0 0 30px rgba(0, 255, 255, 0.4);
    min-height: 360px;
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
}

.canvas-area {
    display: block;
    width: 100%;
    height: 100%;
<<<<<<< HEAD
    touch-action: none;
}

/* Visual-only canvas texture; not part of the saved image */
.canvas-weave {
    position: absolute;
    inset: 0;
    pointer-events: none;
    background:
        repeating-linear-gradient(0deg, rgba(160, 175, 180, 0.05) 0 1px, transparent 1px 3px),
        repeating-linear-gradient(90deg, rgba(160, 175, 180, 0.05) 0 1px, transparent 1px 3px);
    mix-blend-mode: screen;
=======
    cursor: crosshair;
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
}

.brush-preview {
    position: absolute;
<<<<<<< HEAD
    pointer-events: none;
    border: 2px solid;
    border-radius: 50%;
    transform: translate(-50%, -50%);
    background: rgba(255, 255, 255, 0.15);
}

.hint {
    display: block;
    margin-top: 1rem;
}

@media (max-width: 860px) {
    .layout {
        grid-template-columns: 1fr;
    }
}
=======
    transform: translate(-50%, -50%);
    border: 2px solid;
    border-radius: 999px;
    pointer-events: none;
    mix-blend-mode: screen;
}

.canvas-overlay {
    position: absolute;
    inset: 0;
    pointer-events: none;
    background: repeating-linear-gradient(0deg, rgba(255, 255, 255, 0.04) 0px, rgba(255, 255, 255, 0.04) 1px,
            transparent 1px, transparent 6px);
    mix-blend-mode: screen;
}

.canvas-hint {
    font-family: 'VT323', monospace;
    color: #BBD7FF;
    font-size: 1rem;
}

@media (max-width: 900px) {
    .tool-row {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 600px) {
    .swatch-grid {
        grid-template-columns: repeat(3, minmax(0, 1fr));
    }

    .color-picker {
        flex-wrap: wrap;
    }

    .color-label {
        font-size: 0.9rem;
    }

    .canvas-frame {
        min-height: 300px;
    }
}
>>>>>>> 6ba1702decb29e65ce994a62886518e609a3f1be
</style>
