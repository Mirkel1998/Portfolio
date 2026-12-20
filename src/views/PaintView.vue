<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const canvasRef = ref(null)
const frameRef = ref(null)
const ctx = ref(null)
const isDrawing = ref(false)
const brushSize = ref(16)
const brushColor = ref('#d9d6cc')
const tool = ref('brush')
const showCursor = ref(false)
const cursorPos = ref({ x: 0, y: 0 })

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

const setCanvasSize = () => {
    const canvas = canvasRef.value
    const frame = frameRef.value
    if (!canvas || !frame) return

    // Keep the existing painting when the window is resized
    const previous = document.createElement('canvas')
    previous.width = canvas.width
    previous.height = canvas.height
    if (canvas.width && canvas.height) previous.getContext('2d').drawImage(canvas, 0, 0)

    const rect = frame.getBoundingClientRect()
    canvas.width = Math.max(320, Math.floor(rect.width))
    canvas.height = Math.max(360, Math.floor(rect.height))

    const context = canvas.getContext('2d')
    ctx.value = context
    context.lineJoin = 'round'
    context.lineCap = 'round'
    context.fillStyle = backgroundColor
    context.fillRect(0, 0, canvas.width, canvas.height)
    if (previous.width && previous.height) context.drawImage(previous, 0, 0)
}

const getPoint = (event) => {
    const canvas = canvasRef.value
    const rect = canvas.getBoundingClientRect()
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
}

const startDrawing = (event) => {
    if (!ctx.value) return
    isDrawing.value = true
    loadBristles()
    last = getPoint(event)
    strokeSegment(last, { x: last.x + 0.01, y: last.y + 0.01 })
}

const stopDrawing = () => {
    isDrawing.value = false
    last = null
}

const handlePointerMove = (event) => {
    if (!canvasRef.value) return
    const point = getPoint(event)
    cursorPos.value = point
    if (isDrawing.value && last) {
        strokeSegment(last, point)
        last = point
    }
}

const handlePointerLeave = () => {
    showCursor.value = false
    stopDrawing()
}

const handlePointerEnter = () => {
    showCursor.value = true
}

const clearCanvas = () => {
    if (!ctx.value || !canvasRef.value) return
    ctx.value.fillStyle = backgroundColor
    ctx.value.fillRect(0, 0, canvasRef.value.width, canvasRef.value.height)
}

const downloadArt = () => {
    if (!canvasRef.value) return
    const link = document.createElement('a')
    link.href = canvasRef.value.toDataURL('image/png')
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
    window.addEventListener('resize', setCanvasSize)
})

onBeforeUnmount(() => {
    window.removeEventListener('resize', setCanvasSize)
})
</script>

<template>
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
            </div>
        </div>
    </section>
</template>

<style scoped>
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
}

.tool-row {
    display: grid;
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
}

.swatch-grid {
    display: grid;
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
}

.color-picker {
    display: flex;
    align-items: center;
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
}

.canvas-frame {
    position: relative;
    width: 100%;
    height: min(66vh, 620px);
    min-height: 360px;
    overflow: hidden;
    cursor: none;
}

.canvas-area {
    display: block;
    width: 100%;
    height: 100%;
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
}

.brush-preview {
    position: absolute;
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
</style>
