<script setup>
import { ref } from 'vue'
import ServiceModal from '@/components/ServiceModal.vue'

const cards = [
  {
    id: 'ID_ENV_01',
    icon: 'filter_hdr',
    title: 'Environnement',
    footer: 'DÉTAILS MODULE',
    groups: [
      {
        heading: 'GESTION DES DÉCHETS',
        items: ['Plans stratégiques', 'Dossiers PCGDS', 'Optimisation de collecte', 'Formation & Audit'],
      },
      {
        heading: 'RESSOURCES EN EAU',
        items: ['Audit hydraulique', 'Études EIES', 'Assainissement liquide'],
      },
    ],
    details: [
      {
        title: 'Gestion des déchets',
        description:
          'Expertise complète pour optimiser votre gestion des déchets : plans stratégiques, programmes sur mesure, évaluation des résultats.',
        items: [
          'Études stratégiques pour améliorer la gestion des déchets dans votre commune ou organisation.',
          'Accompagnement à la mise en place de plans communaux pour la gestion des déchets (PCGDS).',
          "Mise en place d'un système de collecte des déchets ménagers et assimilés efficace et efficient.",
          "Élaboration de méthodologies pour caractériser les déchets municipaux et identifier leur composition.",
          "Appui à l'application de la comptabilité analytique dans le secteur des déchets.",
          'Formation des élus et techniciens des communes pour une meilleure compréhension de la gestion des déchets.',
        ],
      },
      {
        title: 'Gestion des ressources en eau',
        items: [
          "Optimisation et gestion durable de vos ressources en eau pour réduire les coûts et améliorer l'efficacité (économies d'eau, audit de consommation).",
          "Conception et dimensionnement d'ouvrages hydrauliques et de dispositifs de traitement pour une gestion optimisée des ressources en eau.",
          "Diagnostic des réseaux d'assainissement et élaboration de schémas directeurs pour une gestion efficace des eaux usées et des eaux pluviales.",
          'Études hydrologiques et hydrauliques pour améliorer la gestion des eaux et prévenir les inondations.',
          "Réalisation d'études d'impact environnemental et social (EIES) pour identifier et atténuer les impacts des projets sur l'environnement et les populations locales.",
        ],
      },
    ],
  },
  {
    id: 'ID_DD_02',
    icon: 'account_balance',
    title: 'Développement Durable',
    footer: 'CONSULTER SOLUTIONS',
    groups: [
      {
        heading: 'GOUVERNANCE LOCALE',
        items: ['Programmation de projets', 'Gestion communale', 'SIG municipal', "Appels d'offres techniques"],
      },
    ],
    details: [
      {
        title: 'Programmation et pilotage de projets',
        description: 'Développement Durable & Gouvernance Locale.',
        items: [
          "Accompagnement à l'élaboration d'un plan de gestion des services techniques communaux pour une gestion optimisée des services municipaux.",
          "Aide à la mise en place d'un système d'information géographique (SIG) pour une meilleure gestion de votre commune.",
          "Élaboration d'appels d'offres et de consultations pour des projets de développement durable.",
          'Développement de solutions métiers SIG pour répondre à des besoins spécifiques, tels que le recouvrement des taxes.',
        ],
      },
    ],
  },
  {
    id: 'ID_GEO_03',
    icon: 'map',
    title: 'Géomatique',
    footer: 'SPATIAL ENGINE',
    groups: [
      {
        heading: "SYSTÈMES D'INFORMATION",
        items: ['Conception de bases de données', 'Analyse spatiale avancée', 'Cartographie numérique'],
      },
      {
        heading: 'DÉVELOPPEMENT APP',
        items: ['Apps géospatiales personnalisées', 'Dashboards de monitoring'],
      },
    ],
    details: [
      {
        title: "Systèmes d'Information Géographique (SIG)",
        items: [
          'Conception, planification et mise en œuvre de projets SIG pour améliorer la gestion de vos données géographiques.',
          'Développement de solutions métiers SIG pour répondre à vos besoins spécifiques.',
          'Intégration et analyse de données géospatiales pour une prise de décision éclairée.',
        ],
      },
      {
        title: "Développement d'applications métier",
        items: [
          "Création d'applications géospatiales personnalisées pour des utilisations spécifiques (planification urbaine, gestion des ressources naturelles, analyse de l'environnement).",
        ],
      },
      {
        title: 'Analyse spatiale',
        items: [
          "Utilisation d'outils avancés d'analyse spatiale pour extraire des informations significatives à partir de vos données géographiques.",
        ],
      },
    ],
  },
]

const activeCard = ref(null)

function openModal(card) {
  activeCard.value = card
}

function closeModal() {
  activeCard.value = null
}
</script>

<template>
  <section id="services" class="py-24 bg-surface-container-low border-y border-outline/10">
    <div class="max-w-[1440px] mx-auto px-margin-mobile md:px-margin-desktop">
      <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-4">
        <div>
          <span class="section-eyebrow font-label-caps">[02] DOMAINES D'INTERVENTION</span>
          <h2 class="font-display-lg text-display-lg-mobile md:text-display-lg text-on-surface mt-4">Solutions Techniques Intégrées</h2>
        </div>
        <p class="max-w-md text-on-surface-variant font-body-md border-l-2 border-primary pl-6">
          Une expertise transversale couvrant l'environnement, le développement urbain et la donnée spatiale.
        </p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-gutter">
        <div
          v-for="card in cards"
          :key="card.id"
          class="group relative bg-surface-container-lowest border border-outline/20 p-8 flex flex-col h-full hover:border-primary transition-all duration-500 overflow-hidden"
        >
          <div class="w-12 h-12 flex items-center justify-center bg-primary-container/10 text-primary mb-8 group-hover:bg-primary group-hover:text-white transition-colors duration-500">
            <span class="material-symbols-outlined">{{ card.icon }}</span>
          </div>
          <h3 class="font-headline-md text-headline-md text-on-surface mb-6">{{ card.title }}</h3>
          <div class="space-y-6 flex-grow">
            <div v-for="group in card.groups" :key="group.heading">
              <h4 class="font-label-caps text-label-caps text-primary mb-2 flex items-center gap-2">
                <span class="w-1.5 h-1.5 bg-primary"></span> {{ group.heading }}
              </h4>
              <ul class="text-sm space-y-1 text-on-surface-variant font-body-md">
                <li v-for="item in group.items" :key="item" class="flex gap-2"><span class="text-primary">+</span> {{ item }}</li>
              </ul>
            </div>
          </div>
          <button
            type="button"
            class="mt-8 pt-6 border-t border-outline/10 flex justify-between items-center w-full text-left group-hover:translate-x-2 transition-transform duration-300 focus:outline-none focus-visible:text-primary"
            @click="openModal(card)"
          >
            <span class="font-label-caps text-label-caps text-on-surface-variant">See more</span>
            <span class="material-symbols-outlined text-primary">arrow_forward</span>
          </button>
        </div>
      </div>
    </div>
    <ServiceModal :card="activeCard" @close="closeModal" />
  </section>
</template>
