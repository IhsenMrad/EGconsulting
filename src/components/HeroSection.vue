<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const modules = import.meta.glob('../../images/gallery/*.{jpeg,jpg,png}', {
  eager: true,
  import: 'default',
})

const slides = Object.entries(modules)
  .sort(([a], [b]) => a.localeCompare(b))
  .map(([, src]) => src)
  .slice(0, 5)

const current = ref(0)
let timer = null

function go(index) {
  current.value = index
}

onMounted(() => {
  timer = setInterval(() => {
    current.value = (current.value + 1) % slides.length
  }, 4500)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <header class="w-full grid grid-cols-1 lg:grid-cols-2 border-b border-outline/10">
    <!-- Left Column: Text -->
    <div class="hero-texture relative flex flex-col justify-center bg-[#F2F2F2] px-margin-mobile py-16 md:px-16 lg:pl-20 lg:pr-14 min-h-[550px]">
      <h1 class="text-[28px] md:text-[32px] leading-[1.15] tracking-tight uppercase text-[#1E1E2E]">
        <span class="font-light">Votre </span>
        <span class="font-bold">Partenaire de Confiance pour des </span>
        <span class="font-light">Projets</span>
      </h1>
      <h2 class="mt-2 text-[30px] md:text-[34px] font-bold uppercase leading-tight text-primary">
        Durables &amp; Innovants.
      </h2>
      <p class="mt-5 max-w-[85%] text-[15px] leading-[1.6] text-[#4A4A4A]">
        Nous vous accompagnons dans la conception et la mise en œuvre de solutions personnalisées et respectueuses de l'environnement, contribuant ainsi à un développement socio-économique durable.
      </p>
      <div class="mt-8 flex flex-wrap gap-4">
        <a
          href="#services"
          class="inline-flex items-center gap-2 rounded-[5px] bg-primary px-6 py-3 text-[12px] font-bold uppercase tracking-wider text-on-primary hover:opacity-90 transition-opacity"
        >
          Lire plus
          <span class="material-symbols-outlined text-[18px]">arrow_forward</span>
        </a>
        <a
          href="#contact"
          class="inline-flex items-center gap-2 rounded-[5px] bg-[#1A1A2E] px-6 py-3 text-[12px] font-bold uppercase tracking-wider text-white hover:opacity-90 transition-opacity"
        >
          Demandez une consultation
          <span class="material-symbols-outlined text-[18px]">arrow_forward</span>
        </a>
      </div>
    </div>

    <!-- Right Column: Image Carousel -->
    <div class="relative min-h-[550px] overflow-hidden">
      <img
        v-for="(src, i) in slides"
        :key="i"
        :src="src"
        alt="EGconsulting en action"
        class="absolute inset-0 h-full w-full object-cover transition-opacity duration-1000"
        :class="i === current ? 'opacity-100' : 'opacity-0'"
      />
      <!-- Carousel dash indicators -->
      <div class="absolute bottom-6 left-6 z-10 flex items-center gap-2">
        <button
          v-for="(src, i) in slides"
          :key="i"
          type="button"
          @click="go(i)"
          class="h-[3px] w-5 rounded-full transition-colors duration-300"
          :class="i === current ? 'bg-primary' : 'bg-white/70 hover:bg-white'"
          :aria-label="`Aller à l'image ${i + 1}`"
        ></button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.hero-texture {
  background-image:
    repeating-linear-gradient(
      135deg,
      rgba(0, 0, 0, 0.015) 0px,
      rgba(0, 0, 0, 0.015) 1px,
      transparent 1px,
      transparent 14px
    ),
    linear-gradient(120deg, #f4f4f4 0%, #ececec 60%, #f2f2f2 100%);
}
</style>
