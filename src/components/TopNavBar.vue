<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import logoUrl from '../../images/logo.png'

const scrolled = ref(false)

function handleScroll() {
  scrolled.value = window.scrollY > 50
}

onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))
</script>

<template>
  <!-- Top Info Bar -->
  <div class="bg-primary text-white">
    <div class="flex items-center justify-between gap-4 w-full px-margin-mobile md:px-margin-desktop py-2 max-w-[1280px] mx-auto text-[12px] font-normal normal-case tracking-normal">
      <!-- Social Icons -->
      <div class="flex items-center gap-2">
        <a
          href="#"
          aria-label="Facebook"
          class="w-6 h-6 rounded-full bg-white text-primary flex items-center justify-center hover:opacity-90 transition-opacity"
        >
          <svg class="w-3 h-3" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M13.5 21v-8h2.7l.4-3.1h-3.1V7.9c0-.9.25-1.5 1.55-1.5H16.7V3.6c-.29-.04-1.28-.13-2.43-.13-2.4 0-4.05 1.47-4.05 4.16v2.32H7.5V13h2.72v8h3.28z" />
          </svg>
        </a>
        <a
          href="https://www.linkedin.com/in/linda-gharbi-087a4b205/"
          target="_blank"
          rel="noopener noreferrer"
          aria-label="LinkedIn"
          class="w-6 h-6 rounded-full bg-white text-primary flex items-center justify-center hover:opacity-90 transition-opacity"
        >
          <svg class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M20.45 20.45h-3.56v-5.57c0-1.33-.02-3.04-1.85-3.04-1.85 0-2.14 1.45-2.14 2.94v5.67H9.35V9h3.41v1.56h.05c.48-.9 1.64-1.85 3.37-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28zM5.34 7.43a2.07 2.07 0 1 1 0-4.14 2.07 2.07 0 0 1 0 4.14zM7.12 20.45H3.56V9h3.56v11.45zM22.22 0H1.77C.79 0 0 .77 0 1.72v20.56C0 23.23.79 24 1.77 24h20.45c.98 0 1.78-.77 1.78-1.72V1.72C24 .77 23.2 0 22.22 0z" />
          </svg>
        </a>
      </div>
      <!-- Contact Info -->
      <div class="flex items-center gap-4 md:gap-8">
        <a href="tel:+21651000353" class="flex items-center gap-1.5 hover:opacity-90 transition-opacity">
          <span class="material-symbols-outlined text-[16px]">call</span>
          <span class="hidden sm:inline">+216 51 000 353</span>
        </a>
        <a href="mailto:contact@eg-consulting.tn" class="flex items-center gap-1.5 hover:opacity-90 transition-opacity">
          <span class="material-symbols-outlined text-[16px]">mail</span>
          <span class="hidden sm:inline">contact@eg-consulting.tn</span>
        </a>
        <span class="hidden lg:flex items-center gap-1.5">
          <span class="material-symbols-outlined text-[16px]">location_on</span>
          <span>Rue de la Bousse 1, El Ghazela, 1052, Ariana</span>
        </span>
      </div>
    </div>
  </div>

  <nav
    :class="scrolled ? 'shadow-md' : ''"
    class="bg-[#FFFFFF] font-label-caps text-label-caps docked full-width top-0 sticky z-50 border-b border-outline/20"
  >
    <div class="flex justify-between items-center w-full px-margin-desktop py-4 max-w-[1280px] mx-auto">
      <a href="#" class="flex items-center">
        <img :src="logoUrl" alt="EGconsulting" class="h-16 w-auto" />
      </a>
      <div class="hidden md:flex items-center gap-8">
        <a class="text-primary dark:text-primary-fixed border-b border-primary hover:bg-primary-container/10 transition-colors duration-200 py-1" href="#services">Services</a>
        <a class="text-on-surface-variant dark:text-on-surface-variant hover:text-primary hover:bg-primary-container/10 transition-colors duration-200 py-1" href="#about">About</a>
        <a class="text-on-surface-variant dark:text-on-surface-variant hover:text-primary hover:bg-primary-container/10 transition-colors duration-200 py-1" href="#contact">Contact</a>
        <a href="#gallery" class="bg-primary text-on-primary px-6 py-2 rounded shadow-sm hover:opacity-80 transition-opacity">Browse Gallery</a>
      </div>
      <button class="md:hidden text-primary">
        <span class="material-symbols-outlined">menu</span>
      </button>
    </div>
  </nav>
</template>
