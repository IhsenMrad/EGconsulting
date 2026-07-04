<script setup>
import { watch, onUnmounted } from 'vue'

const props = defineProps({
  card: { type: Object, default: null },
})

const emit = defineEmits(['close'])

function close() {
  emit('close')
}

function onKeydown(e) {
  if (e.key === 'Escape') close()
}

watch(
  () => props.card,
  (card) => {
    if (card) {
      window.addEventListener('keydown', onKeydown)
      document.body.style.overflow = 'hidden'
    } else {
      window.removeEventListener('keydown', onKeydown)
      document.body.style.overflow = ''
    }
  }
)

onUnmounted(() => {
  window.removeEventListener('keydown', onKeydown)
  document.body.style.overflow = ''
})
</script>

<template>
  <Transition name="modal-fade">
    <div
      v-if="card"
      class="fixed inset-0 z-[100] flex items-center justify-center p-margin-mobile md:p-8"
      @click.self="close"
    >
      <div class="absolute inset-0 bg-on-background/60 backdrop-blur-sm"></div>
      <div
        class="relative z-10 w-full max-w-3xl max-h-[85vh] overflow-y-auto bg-surface-container-lowest border border-outline/20 shadow-2xl"
      >
        <!-- Header -->
        <div class="sticky top-0 bg-surface-container-lowest border-b border-outline/10 px-8 py-6 flex items-start justify-between gap-4">
          <div class="flex items-center gap-4">
            <div class="w-12 h-12 flex items-center justify-center bg-primary text-white shrink-0">
              <span class="material-symbols-outlined">{{ card.icon }}</span>
            </div>
            <div>
              <h3 class="font-headline-md text-headline-md text-on-surface">{{ card.title }}</h3>
            </div>
          </div>
          <button
            class="w-10 h-10 flex items-center justify-center border border-outline/20 text-on-surface-variant hover:border-primary hover:text-primary transition-colors shrink-0"
            aria-label="Fermer"
            @click="close"
          >
            <span class="material-symbols-outlined">close</span>
          </button>
        </div>

        <!-- Body -->
        <div class="px-8 py-8 space-y-10">
          <div v-for="section in card.details" :key="section.title">
            <h4 class="font-headline-md text-lg text-on-surface mb-2 flex items-center gap-2">
              <span class="w-1.5 h-1.5 bg-primary"></span> {{ section.title }}
            </h4>
            <p v-if="section.description" class="font-body-md text-on-surface-variant mb-4 leading-relaxed">
              {{ section.description }}
            </p>
            <ul class="space-y-2 text-on-surface-variant font-body-md">
              <li v-for="item in section.items" :key="item" class="flex gap-3">
                <span class="text-primary mt-0.5 shrink-0">+</span>
                <span class="leading-relaxed">{{ item }}</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- Footer -->
        <div class="sticky bottom-0 bg-surface-container-lowest border-t border-outline/10 px-8 py-4 flex justify-end">
          <button
            class="border border-primary text-primary px-8 py-3 font-label-caps text-label-caps hover:bg-primary hover:text-white transition-all duration-300"
            @click="close"
          >
            FERMER
          </button>
        </div>
      </div>
    </div>
  </Transition>
</template>

<style scoped>
.modal-fade-enter-active,
.modal-fade-leave-active {
  transition: opacity 0.25s ease;
}
.modal-fade-enter-from,
.modal-fade-leave-to {
  opacity: 0;
}
</style>
