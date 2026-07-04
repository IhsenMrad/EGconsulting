<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { RouterLink } from 'vue-router'

const modules = import.meta.glob('../../images/gallery/*.{jpeg,jpg,png}', {
  eager: true,
  import: 'default',
})

const photos = Object.entries(modules)
  .sort(([a], [b]) => a.localeCompare(b))
  .map(([, src]) => src)

const activeIndex = ref(null)

function openLightbox(i) {
  activeIndex.value = i
}

function closeLightbox() {
  activeIndex.value = null
}

function next() {
  if (activeIndex.value === null) return
  activeIndex.value = (activeIndex.value + 1) % photos.length
}

function prev() {
  if (activeIndex.value === null) return
  activeIndex.value = (activeIndex.value - 1 + photos.length) % photos.length
}

function onKey(e) {
  if (activeIndex.value === null) return
  if (e.key === 'Escape') closeLightbox()
  else if (e.key === 'ArrowRight') next()
  else if (e.key === 'ArrowLeft') prev()
}

onMounted(() => window.addEventListener('keydown', onKey))
onUnmounted(() => window.removeEventListener('keydown', onKey))
</script>

<template>
  <main class="min-h-screen bg-white">
    <!-- Header -->
    <div class="max-w-[1440px] mx-auto px-margin-mobile md:px-margin-desktop pt-28 pb-10">
      <div class="flex items-center justify-between gap-4">
        <div class="leading-tight">
          <p class="font-bold uppercase tracking-wide text-[15px] text-[#1A1A2E]">Consultez notre</p>
          <h1 class="font-bold uppercase text-[28px] md:text-[36px] text-primary">Galerie des projets</h1>
        </div>
        <RouterLink
          to="/"
          class="inline-flex items-center gap-2 rounded-full bg-[#1A1A2E] px-6 py-3 text-[12px] font-bold uppercase tracking-wider text-white hover:opacity-90 transition-opacity whitespace-nowrap"
        >
          <span class="material-symbols-outlined text-[18px]">arrow_back</span>
          Retour
        </RouterLink>
      </div>
    </div>

    <!-- Grid -->
    <div class="max-w-[1440px] mx-auto px-margin-mobile md:px-margin-desktop pb-24">
      <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-0">
        <div
          v-for="(src, i) in photos"
          :key="i"
          class="relative aspect-[10/9] overflow-hidden group cursor-pointer"
          @click="openLightbox(i)"
        >
          <img
            :src="src"
            alt="Projet EGconsulting"
            class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
          />
          <div
            class="absolute inset-0 flex items-center justify-center bg-primary/75 opacity-0 group-hover:opacity-100 transition-opacity duration-300"
          >
            <span class="material-symbols-outlined text-black text-5xl font-bold">add</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Lightbox -->
    <transition name="fade">
      <div
        v-if="activeIndex !== null"
        class="fixed inset-0 z-[100] bg-black/90 flex items-center justify-center p-4"
        @click.self="closeLightbox"
      >
        <button
          type="button"
          class="absolute top-6 right-6 text-white/80 hover:text-white"
          @click="closeLightbox"
          aria-label="Fermer"
        >
          <span class="material-symbols-outlined text-4xl">close</span>
        </button>
        <button
          type="button"
          class="absolute left-4 md:left-8 text-white/70 hover:text-white"
          @click.stop="prev"
          aria-label="Précédent"
        >
          <span class="material-symbols-outlined text-5xl">chevron_left</span>
        </button>
        <img
          :src="photos[activeIndex]"
          alt="Projet EGconsulting"
          class="max-h-[85vh] max-w-[90vw] object-contain shadow-2xl"
        />
        <button
          type="button"
          class="absolute right-4 md:right-8 text-white/70 hover:text-white"
          @click.stop="next"
          aria-label="Suivant"
        >
          <span class="material-symbols-outlined text-5xl">chevron_right</span>
        </button>
        <div class="absolute bottom-6 left-1/2 -translate-x-1/2 text-white/70 font-label-caps text-label-caps">
          {{ activeIndex + 1 }} / {{ photos.length }}
        </div>
      </div>
    </transition>
  </main>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
