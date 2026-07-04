<script setup>
const modules = import.meta.glob('../../images/gallery/sps/*.{jpeg,jpg,png}', {
  eager: true,
  import: 'default',
})

const logos = Object.entries(modules)
  .sort(([a], [b]) => a.localeCompare(b))
  .map(([, src]) => src)
</script>

<template>
  <section class="py-24 px-margin-mobile md:px-margin-desktop max-w-[1440px] mx-auto">
    <div class="text-center mb-16">
      <span class="font-label-caps text-label-caps text-primary tracking-widest block mb-4">RELIABILITY</span>
      <h2 class="font-headline-md text-headline-md text-on-surface">Nos Partenaires de Confiance</h2>
    </div>
    <div class="marquee group">
      <div class="marquee-track">
        <div
          v-for="(logo, i) in [...logos, ...logos]"
          :key="i"
          class="marquee-item flex items-center justify-center h-24 px-6 grayscale opacity-60 hover:grayscale-0 hover:opacity-100 transition-all duration-500"
        >
          <img class="max-h-full w-auto object-contain" :src="logo" alt="Partner logo" />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.marquee {
  overflow: hidden;
  width: 100%;
  -webkit-mask-image: linear-gradient(to right, transparent, #000 8%, #000 92%, transparent);
  mask-image: linear-gradient(to right, transparent, #000 8%, #000 92%, transparent);
}
.marquee-track {
  display: flex;
  width: max-content;
  animation: marquee-scroll 35s linear infinite;
}
.marquee:hover .marquee-track {
  animation-play-state: paused;
}
.marquee-item {
  flex: 0 0 auto;
}
@keyframes marquee-scroll {
  from {
    transform: translateX(0);
  }
  to {
    transform: translateX(-50%);
  }
}
</style>
