<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

import polaroid1 from '../components/images/polaroid1.jpg';
import polaroid2 from '../components/images/polaroid2.jpg';
import polaroid3 from '../components/images/polaroid3.jpg';
import forrestPolaroid1 from '../components/images/forrestPolaroid1.jpg';
import forrestPolaroid2 from '../components/images/forrestPolaroid2.jpg';
import forrestPolaroid3 from '../components/images/forrestPolaroid3.jpg';
import berryPolaroid1 from '../components/images/berryPolaroid1.jpg';
import berryPolaroid2 from '../components/images/berryPolaroid2.jpg';
import kittyPolaroid1 from '../components/images/kittyPolaroid1.jpg';
import darkPolaroid1 from '../components/images/darkPolaroid1.jpg';
import darkPolaroid2 from '../components/images/darkPolaroid2.jpg';
import darkPolaroid3 from '../components/images/darkPolaroid3.jpg';
import drone1 from '../components/images/drone1.jpg';
import drone2 from '../components/images/drone2.jpg';
import drone3 from '../components/images/drone3.png';
import drone4 from '../components/images/drone4.png';

// Every image dropped into src/components/images/paintings/ shows up here automatically.
// The file name becomes the title: "starry-field.jpg" -> "Starry field".
const paintingFiles = import.meta.glob('../components/images/paintings/*.{jpg,jpeg,png,webp}', {
    eager: true,
    import: 'default',
});

const toTitle = (path) => {
    const name = path.split('/').pop().replace(/\.[^.]+$/, '').replace(/[-_]+/g, ' ').replace(/([a-z])(\d)/gi, '$1 $2').trim();
    return name.charAt(0).toUpperCase() + name.slice(1);
};

const paintings = Object.entries(paintingFiles)
    .sort(([a], [b]) => a.localeCompare(b))
    .map(([path, src]) => ({ src, title: toTitle(path), kind: 'paintings', tag: 'Painting' }));

const tones = ['', 'tone-verdigris', 'tone-charcoal', 'tone-violet', 'tone-bone'];
const frameClass = (image, index) => {
    if (image.kind === 'paintings') return ['worn', tones[(index * 3 + 1) % tones.length]];
    return image.kind === 'photos' ? '' : 'framed';
};

const photos = [
    { src: darkPolaroid2, title: 'They are coming', tag: 'Artistic' },
    { src: forrestPolaroid1, title: 'Turning a leaf', tag: 'Nature' },
    { src: polaroid2, title: 'Rotting away', tag: 'Photography' },
    { src: berryPolaroid1, title: 'Before', tag: 'Nature' },
    { src: darkPolaroid3, title: 'Staring', tag: 'Artistic' },
    { src: polaroid1, title: 'Transparent', tag: 'Photography' },
    { src: kittyPolaroid1, title: 'Kitty', tag: 'Animals' },
    { src: forrestPolaroid3, title: 'Tunnel Vision', tag: 'Nature' },
    { src: berryPolaroid2, title: 'Stages of life', tag: 'Nature' },
    { src: polaroid3, title: 'Embers', tag: 'Photography' },
    { src: forrestPolaroid2, title: 'Shiny Greens', tag: 'Nature' },
    { src: darkPolaroid1, title: 'Watching', tag: 'Artistic' },
].map((p) => ({ ...p, kind: 'photos' }));

const drone = [
    { src: drone1, title: 'Twilight', tag: 'Drone' },
    { src: drone2, title: 'Another Perspective', tag: 'Drone' },
    { src: drone3, title: 'Sunset', tag: 'Drone' },
    { src: drone4, title: 'Daytime', tag: 'Drone' },
].map((p) => ({ ...p, kind: 'drone' }));

const filters = [
    { key: 'all', label: 'Everything' },
    { key: 'paintings', label: 'Paintings' },
    { key: 'photos', label: 'Photographs' },
    { key: 'drone', label: 'From above' },
];

const activeFilter = ref('all');
const selectedImage = ref(null);

const allImages = [...paintings, ...photos, ...drone];
const visibleImages = computed(() =>
    activeFilter.value === 'all' ? allImages : allImages.filter((img) => img.kind === activeFilter.value)
);
const showPaintingsPlaceholder = computed(
    () => paintings.length === 0 && (activeFilter.value === 'all' || activeFilter.value === 'paintings')
);

const currentIndex = computed(() =>
    selectedImage.value ? visibleImages.value.findIndex((img) => img.src === selectedImage.value.src) : -1
);

const openLightbox = (image) => {
    selectedImage.value = image;
};

const closeLightbox = () => {
    selectedImage.value = null;
};

const nextImage = () => {
    const list = visibleImages.value;
    selectedImage.value = list[(currentIndex.value + 1) % list.length];
};

const previousImage = () => {
    const list = visibleImages.value;
    selectedImage.value = list[(currentIndex.value - 1 + list.length) % list.length];
};

const handleKeydown = (e) => {
    if (!selectedImage.value) return;
    if (e.key === 'ArrowRight') nextImage();
    else if (e.key === 'ArrowLeft') previousImage();
    else if (e.key === 'Escape') closeLightbox();
};

onMounted(() => window.addEventListener('keydown', handleKeydown));
onUnmounted(() => window.removeEventListener('keydown', handleKeydown));
</script>

<template>
    <section class="gallery">
        <header class="gallery-head">
            <h1 class="brush-title">The gallery</h1>
            <p class="hand">paintings, polaroids and views from above</p>

            <div class="filters" role="group" aria-label="Filter the gallery">
                <button v-for="f in filters" :key="f.key" type="button" class="filter"
                    :class="{ active: activeFilter === f.key }" :aria-pressed="activeFilter === f.key"
                    @click="activeFilter = f.key">
                    {{ f.label }}
                </button>
            </div>
        </header>

        <div class="page-wrap">
            <div v-if="showPaintingsPlaceholder" class="easel paper">
                <p class="hand">on the easel</p>
                <h2>Paintings are drying</h2>
                <p>
                    New canvases will hang here soon. Add image files to
                    <code>src/components/images/paintings/</code> and they appear in this gallery automatically.
                </p>
            </div>

            <div class="wall">
                <button v-for="(image, index) in visibleImages" :key="image.src" type="button" class="piece"
                    :style="{ '--tilt': ((index % 5) - 2) * 0.7 + 'deg' }" :aria-label="`Open ${image.title}`"
                    @click="openLightbox(image)">
                    <span class="framed-wrap" :class="frameClass(image, index)">
                        <img :src="image.src" :alt="image.title" loading="lazy" />
                    </span>
                    <span class="label">
                        <span class="label-title">{{ image.title }}</span>
                        <span class="label-tag">{{ image.tag }}</span>
                    </span>
                </button>
            </div>
        </div>

        <transition name="fade">
            <div v-if="selectedImage" class="lightbox" role="dialog" aria-modal="true" :aria-label="selectedImage.title"
                @click="closeLightbox">
                <button class="lb-btn close" aria-label="Close" @click.stop="closeLightbox">&times;</button>
                <button class="lb-btn prev" aria-label="Previous image" @click.stop="previousImage">&lsaquo;</button>
                <button class="lb-btn next" aria-label="Next image" @click.stop="nextImage">&rsaquo;</button>

                <figure class="lb-content" @click.stop>
                    <img :src="selectedImage.src" :alt="selectedImage.title" />
                    <figcaption>
                        <span class="lb-title">{{ selectedImage.title }}</span>
                        <span class="hand">{{ currentIndex + 1 }} / {{ visibleImages.length }}</span>
                    </figcaption>
                </figure>
            </div>
        </transition>
    </section>
</template>

<style scoped>
.gallery-head {
    text-align: center;
    padding: 3.5rem 1rem 2rem;
}

.gallery-head .hand {
    display: block;
    margin: 1rem 0 1.6rem;
}

.filters {
    display: flex;
    gap: 0.6rem;
    justify-content: center;
    flex-wrap: wrap;
}

.filter {
    font-family: var(--font-display);
    font-weight: 600;
    font-size: 1rem;
    padding: 0.4rem 1.2rem;
    color: var(--canvas);
    background: transparent;
    border: 2px solid var(--ultramarine);
    border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px;
    cursor: pointer;
    transition: background-color 0.2s, color 0.2s, transform 0.2s;
}

.filter:hover {
    transform: rotate(-2deg);
}

.filter.active {
    background: var(--ultramarine);
    color: var(--canvas);
}

.easel {
    max-width: 640px;
    margin: 0 auto 3.5rem;
    text-align: center;
}

.easel h2 {
    font-size: 1.9rem;
    color: var(--heading);
    margin-bottom: 0.5rem;
}

.easel code {
    font-size: 0.9rem;
    background: rgba(169, 184, 162, 0.12);
    padding: 0.1rem 0.4rem;
    border-radius: 3px;
}

/* Hung like a salon wall: uneven columns, each piece slightly crooked */
.wall {
    columns: 3 280px;
    column-gap: 2.2rem;
}

.piece {
    display: block;
    width: 100%;
    break-inside: avoid;
    margin: 0 0 2.4rem;
    padding: 0;
    background: none;
    border: 0;
    text-align: left;
    cursor: zoom-in;
    font: inherit;
    color: inherit;
    transform: rotate(var(--tilt));
    transition: transform 0.3s ease;
}

.piece:hover {
    transform: rotate(0deg) translateY(-6px);
}

.framed-wrap {
    display: block;
}

.framed-wrap:not(.framed):not(.worn) img {
    box-shadow: 5px 9px 18px rgba(0, 0, 0, 0.6);
}

.framed-wrap img {
    display: block;
    width: 100%;
    height: auto;
}

.label {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    gap: 0.6rem;
    margin-top: 0.7rem;
    padding: 0 0.2rem;
}

.label-title {
    font-family: var(--font-display);
    font-style: italic;
    font-weight: 600;
    color: var(--canvas);
}

.label-tag {
    font-family: var(--font-hand);
    font-size: 1.2rem;
    color: var(--burnt);
}

.lightbox {
    position: fixed;
    inset: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1.5rem;
    background: rgba(2, 3, 4, 0.96);
}

.lb-content {
    margin: 0;
    max-width: min(92vw, 1100px);
    text-align: center;
}

.lb-content img {
    max-width: 100%;
    max-height: 78vh;
    border: 10px solid #2a2d33;
    box-shadow: 0 0 0 3px #0c0d10, 0 20px 50px rgba(0, 0, 0, 0.8);
}

.lb-content figcaption {
    display: flex;
    justify-content: center;
    gap: 1.2rem;
    align-items: baseline;
    margin-top: 1rem;
    color: var(--canvas);
}

.lb-title {
    font-family: var(--font-display);
    font-style: italic;
    font-size: 1.6rem;
}

.lb-content .hand {
    color: var(--cadmium);
    transform: none;
}

.lb-btn {
    position: absolute;
    width: 52px;
    height: 52px;
    font-size: 2.4rem;
    line-height: 1;
    color: var(--night-deep);
    background: var(--cadmium);
    border: 0;
    border-radius: 50% 45% 55% 48%;
    cursor: pointer;
    transition: transform 0.2s;
}

.lb-btn:hover {
    transform: scale(1.12) rotate(-6deg);
}

.lb-btn.close {
    top: 1.2rem;
    right: 1.2rem;
}

.lb-btn.prev {
    left: 1.2rem;
    top: 50%;
}

.lb-btn.next {
    right: 1.2rem;
    top: 50%;
}

.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
}
</style>
