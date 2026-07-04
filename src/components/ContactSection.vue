<script setup>
import { ref } from 'vue'

const WHATSAPP_NUMBER = '21651000353'

const form = ref({
  name: '',
  company: '',
  service: 'Environnement & Déchets',
  message: '',
})

function sendToWhatsApp() {
  const { name, company, service, message } = form.value
  const lines = [
    'Bonjour EGconsulting,',
    '',
    name && `Nom : ${name}`,
    company && `Entreprise : ${company}`,
    service && `Service d'intérêt : ${service}`,
    message && `Message : ${message}`,
  ].filter(Boolean)
  const text = encodeURIComponent(lines.join('\n'))
  window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${text}`, '_blank')
}

const contacts = [
  { icon: 'location_on', title: 'SIÈGE SOCIAL', lines: ['Technopôle El Ghazala 2088,', 'Ariana, Tunisia'] },
  { icon: 'call', title: 'TÉLÉPHONE', lines: ['+216 51 000 353'], mono: true },
  { icon: 'mail', title: 'EMAIL', lines: ['contact@egconsulting.tn'] },
]

const services = [
  'Environnement & Déchets',
  'Ressources en Eau',
  'Gouvernance Locale',
  'Géomatique & SIG',
  'Autre',
]
</script>

<template>
  <section id="contact" class="py-24 bg-surface-container-high relative overflow-hidden">
    <div class="max-w-[1440px] mx-auto px-margin-mobile md:px-margin-desktop grid grid-cols-1 md:grid-cols-2 gap-24 relative z-10">
      <div>
        <span class="section-eyebrow font-label-caps">[03] CONTACTS</span>
        <h2 class="font-display-lg text-display-lg-mobile md:text-headline-md text-on-surface mt-4 mb-8">Discutons de votre prochain projet technique</h2>
        <div class="space-y-8">
          <div v-for="contact in contacts" :key="contact.title" class="flex items-start gap-4">
            <div class="w-10 h-10 border border-primary flex items-center justify-center shrink-0">
              <span class="material-symbols-outlined text-primary">{{ contact.icon }}</span>
            </div>
            <div>
              <h4 class="font-label-caps text-label-caps text-on-surface">{{ contact.title }}</h4>
              <p :class="contact.mono ? 'text-on-surface-variant font-mono-data' : 'text-on-surface-variant'">
                <template v-for="(line, i) in contact.lines" :key="i">{{ line }}<br v-if="i < contact.lines.length - 1" /></template>
              </p>
            </div>
          </div>
        </div>
      </div>
      <div class="bg-surface-container-lowest p-8 border border-outline/20">
        <form class="space-y-6" @submit.prevent="sendToWhatsApp">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="space-y-2">
              <label class="font-label-caps text-[10px] text-outline uppercase">Nom Complet</label>
              <input v-model="form.name" class="w-full bg-transparent border-b border-outline/20 py-2 focus:border-primary outline-none transition-colors" type="text" />
            </div>
            <div class="space-y-2">
              <label class="font-label-caps text-[10px] text-outline uppercase">Entreprise</label>
              <input v-model="form.company" class="w-full bg-transparent border-b border-outline/20 py-2 focus:border-primary outline-none transition-colors" type="text" />
            </div>
          </div>
          <div class="space-y-2">
            <label class="font-label-caps text-[10px] text-outline uppercase">Service d'Intérêt</label>
            <select v-model="form.service" class="w-full bg-transparent border-b border-outline/20 py-2 focus:border-primary outline-none transition-colors">
              <option v-for="service in services" :key="service">{{ service }}</option>
            </select>
          </div>
          <div class="space-y-2">
            <label class="font-label-caps text-[10px] text-outline uppercase">Message</label>
            <textarea v-model="form.message" class="w-full bg-transparent border-b border-outline/20 py-2 focus:border-primary outline-none transition-colors resize-none" rows="4"></textarea>
          </div>
          <button type="submit" class="w-full flex items-center justify-center gap-2 bg-primary text-on-primary py-4 font-label-caps text-label-caps tracking-widest hover:opacity-90 transition-opacity">
            <span class="material-symbols-outlined text-[18px]">send</span>
            ENVOYER VIA WHATSAPP
          </button>
        </form>
      </div>
    </div>
    <div class="absolute inset-0 opacity-[0.03] pointer-events-none" style="background-image: url('https://www.transparenttextures.com/patterns/graphy.png');"></div>
  </section>
</template>
