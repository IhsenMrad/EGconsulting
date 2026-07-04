<script setup>
import footerLogo from '../../images/footerlogo.png'

const columns = [
  {
    title: 'SERVICES',
    span: 'col-span-12 md:col-span-4 lg:col-span-2',
    links: ['Environnement', 'Développement Durable', 'Géomatique', 'Développement SIG'],
  },
  {
    title: 'RESSOURCES',
    span: 'col-span-12 md:col-span-4 lg:col-span-2',
    links: ['GIS Portal', 'Career', 'Case Studies', 'Technical Blog'],
  },
]
</script>

<template>
  <footer class="bg-[#242424] border-t border-white/10">
    <div class="grid grid-cols-12 gap-gutter px-margin-desktop py-16 max-w-[1440px] mx-auto">
      <div class="col-span-12 lg:col-span-4 space-y-6">
        <img :src="footerLogo" alt="EGconsulting" class="h-20 w-auto" />
        <p class="text-white/70 font-body-md pr-8">
          Cabinet d'expertise technique spécialisé en ingénierie environnementale et solutions géospatiales de haute précision. Basé en Tunisie, opérant à l'international.
        </p>
        <div class="flex gap-4">
          <a class="text-primary hover:translate-x-1 transition-transform duration-200" href="#">
            <span class="material-symbols-outlined">share</span>
          </a>
          <a class="text-primary hover:translate-x-1 transition-transform duration-200" href="#">
            <span class="material-symbols-outlined">link</span>
          </a>
          <a
            class="text-primary hover:translate-x-1 transition-transform duration-200"
            href="https://www.linkedin.com/in/linda-gharbi-087a4b205/"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="LinkedIn"
          >
            <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
              <path d="M20.45 20.45h-3.56v-5.57c0-1.33-.02-3.04-1.85-3.04-1.85 0-2.14 1.45-2.14 2.94v5.67H9.35V9h3.41v1.56h.05c.48-.9 1.64-1.85 3.37-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28zM5.34 7.43a2.07 2.07 0 1 1 0-4.14 2.07 2.07 0 0 1 0 4.14zM7.12 20.45H3.56V9h3.56v11.45zM22.22 0H1.77C.79 0 0 .77 0 1.72v20.56C0 23.23.79 24 1.77 24h20.45c.98 0 1.78-.77 1.78-1.72V1.72C24 .77 23.2 0 22.22 0z" />
            </svg>
          </a>
        </div>
      </div>
      <div v-for="col in columns" :key="col.title" :class="col.span" class="space-y-4">
        <h4 class="font-label-caps text-label-caps font-bold text-white">{{ col.title }}</h4>
        <ul class="space-y-2 font-body-md text-white/70">
          <li v-for="link in col.links" :key="link"><a class="hover:text-primary transition-colors" href="#">{{ link }}</a></li>
        </ul>
      </div>
      <div class="col-span-12 md:col-span-4 lg:col-span-4 space-y-4">
        <h4 class="font-label-caps text-label-caps font-bold text-white">MENTIONS LÉGALES</h4>
        <ul class="space-y-2 font-body-md text-white/70">
          <li><a class="hover:text-primary transition-colors" href="#">Legal Mentions</a></li>
          <li><a class="hover:text-primary transition-colors" href="#">Privacy Policy</a></li>
        </ul>
      </div>
    </div>
    <div class="bg-primary text-on-primary text-center font-label-caps text-[10px] tracking-widest py-2 px-margin-mobile">
      © 2026 EGconsulting. Technical Geomatics &amp; Environmental Engineering. All rights reserved.
    </div>
  </footer>
</template>
