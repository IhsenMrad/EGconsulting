<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue'

const stats = [
  { label: 'MISSIONS RÉALISÉES', target: 120, pad: 0, suffix: '+', caption: 'Global Operations' },
  { label: 'CLIENTS PARTENAIRES', target: 45, pad: 0, suffix: '+', caption: 'Public & Private Sector' },
  { label: "PAYS D'INTERVENTION", target: 8, pad: 2, suffix: '', caption: 'North Africa & Gulf' },
]

const sectionRef = ref(null)
const displayed = reactive(stats.map(() => 0))
const started = ref(false)
let observer = null

function format(value, pad) {
  const str = String(Math.round(value))
  return pad > 0 ? str.padStart(pad, '0') : str
}

function runCountUp() {
  const duration = 1800
  const start = performance.now()

  function tick(now) {
    const progress = Math.min((now - start) / duration, 1)
    // easeOutExpo for an impressive fast-then-settle feel
    const eased = progress === 1 ? 1 : 1 - Math.pow(2, -10 * progress)
    stats.forEach((stat, i) => {
      displayed[i] = stat.target * eased
    })
    if (progress < 1) requestAnimationFrame(tick)
  }
  requestAnimationFrame(tick)
}

onMounted(() => {
  if (!sectionRef.value) return
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting && !started.value) {
          started.value = true
          runCountUp()
        }
      })
    },
    { threshold: 0.35 }
  )
  observer.observe(sectionRef.value)
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})
</script>

<template>
  <section
    ref="sectionRef"
    class="py-32 px-margin-mobile md:px-margin-desktop bg-[#242424] text-on-secondary-container relative overflow-hidden"
  >
    <!-- Ambient glow -->
    <div class="pointer-events-none absolute -top-40 left-1/4 w-[40rem] h-[40rem] bg-primary/10 rounded-full blur-3xl"></div>
    <div class="pointer-events-none absolute -bottom-40 right-1/4 w-[32rem] h-[32rem] bg-primary/5 rounded-full blur-3xl"></div>

    <div class="max-w-[1440px] mx-auto grid grid-cols-1 md:grid-cols-3 gap-gutter relative z-10">
      <div
        v-for="(stat, i) in stats"
        :key="stat.label"
        :class="[
          'group relative text-center md:text-left border-l-2 border-white/10 pl-8 py-4 transition-all duration-700 hover:border-primary',
          started ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-6',
        ]"
        :style="{ transitionDelay: started ? i * 150 + 'ms' : '0ms' }"
      >
        <span class="font-label-caps text-label-caps text-primary-fixed mb-4 block tracking-widest">{{ stat.label }}</span>
        <div class="font-mono-data text-7xl md:text-8xl font-bold text-white mb-3 leading-none tabular-nums drop-shadow-[0_0_25px_rgba(0,170,173,0.25)]">
          {{ format(displayed[i], stat.pad) }}<span class="text-primary">{{ stat.suffix }}</span>
        </div>
        <p class="text-sm text-outline-variant uppercase tracking-[0.25em]">{{ stat.caption }}</p>
        <div class="mt-4 h-px w-0 bg-gradient-to-r from-primary to-transparent group-hover:w-full transition-all duration-700"></div>
      </div>
    </div>
  </section>
</template>
