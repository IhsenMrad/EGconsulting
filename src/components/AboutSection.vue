<script setup>
import bannerImg from '../../images/image 16.png'

const pillars = [
  {
    icon: 'explore',
    title: 'MISSIONS',
    text: "Accompagner les collectivités et organisations dans la gestion durable de leurs ressources, en alliant expertise environnementale et solutions géospatiales de haute précision.",
  },
  {
    icon: 'visibility',
    title: 'VISION',
    text: "Devenir une référence en ingénierie environnementale et géomatique, en plaçant l'innovation et la durabilité au cœur de chaque projet que nous menons.",
  },
  {
    icon: 'eco',
    title: 'VALEURS',
    text: "Rigueur technique, indépendance, engagement écologique et proximité : des valeurs qui guident chacune de nos interventions au service de nos partenaires.",
  },
]

const features = [
  {
    icon: 'eco',
    title: 'DURABILITÉ',
    text: 'Intégration systématique des enjeux écologiques.',
  },
  {
    icon: 'precision_manufacturing',
    title: 'INNOVATION',
    text: 'Utilisation des dernières technologies géospatiales.',
  },
]
</script>

<template>
  <section
    id="about"
    class="py-24 px-margin-mobile md:px-margin-desktop max-w-[1440px] mx-auto grid grid-cols-1 md:grid-cols-12 gap-gutter items-center"
  >
    <div class="md:col-span-1 text-primary opacity-30 font-label-caps text-label-caps vertical-text hidden md:block">
      [01] QUI SOMMES-NOUS
    </div>
    <div class="md:col-span-5 relative group">
      <div class="absolute -top-4 -left-4 w-12 h-12 border-t-2 border-l-2 border-primary/40"></div>
      <img
        class="w-full aspect-[4/5] object-cover border border-outline/20"
        :src="bannerImg"
        alt="EGconsulting équipe et environnement de travail"
      />
      <div class="absolute -bottom-4 -right-4 w-12 h-12 border-b-2 border-right-2 border-primary/40"></div>
    </div>
    <div class="md:col-span-6 flex flex-col justify-center space-y-6">
      <span class="font-label-caps text-label-caps text-primary tracking-widest block">ENGINEERING EXCELLENCE</span>
      <h3 class="font-display-lg text-display-lg-mobile md:text-headline-md text-on-surface">Experts Indépendants pour Projets Innovants</h3>
      <p class="font-body-lg text-body-lg text-on-surface-variant leading-relaxed">
        EGconsulting regroupe des ingénieurs et spécialistes indépendants dédiés à fournir des solutions durables et sur mesure. Depuis 2022, nous accompagnons nos partenaires dans la réalisation de projets complexes alliant rigueur technique et analyse environnementale.
      </p>
      <div class="grid grid-cols-2 gap-4 pt-4">
        <div
          v-for="feature in features"
          :key="feature.title"
          class="p-4 border border-outline/10 bg-surface-container-lowest hover:border-primary/40 transition-colors"
        >
          <span class="material-symbols-outlined text-primary mb-2">{{ feature.icon }}</span>
          <h4 class="font-label-caps text-label-caps mb-1">{{ feature.title }}</h4>
          <p class="text-xs text-on-surface-variant">{{ feature.text }}</p>
        </div>
      </div>
    </div>
    <div class="md:col-span-12 mt-12 grid grid-cols-1 md:grid-cols-3 gap-gutter">
      <div
        v-for="pillar in pillars"
        :key="pillar.title"
        class="bg-primary text-on-primary rounded-xl p-8 flex flex-col items-center text-center hover:-translate-y-1 transition-transform duration-300"
      >
        <span class="material-symbols-outlined text-5xl mb-4">{{ pillar.icon }}</span>
        <h4 class="font-display-lg text-headline-md tracking-wide mb-3">{{ pillar.title }}</h4>
        <p class="font-body-md text-on-primary/90 leading-relaxed">{{ pillar.text }}</p>
      </div>
    </div>
  </section>
</template>
