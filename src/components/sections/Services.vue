```vue
<script setup>
import { Smile, Sparkles, Zap, Shield, Star, Heart, CheckCircle2 } from 'lucide-vue-next'

const services = [
  { 
    id: 'estetica',
    title: 'Estética Dental', 
    desc: 'Transforme seu sorriso com naturalidade, harmonia e segurança desde a primeira avaliação.',
    icon: Smile,
    gridClass: 'md:col-span-2 md:row-span-2 order-0',
    bgClass: 'bg-[#1A3C34] text-white',
    iconClass: 'bg-white/10 text-[#3DBFAB]',
    descClass: 'text-white/80'
  },
  { 
    id: 'clareamento',
    title: 'Clareamento', 
    desc: 'Dentes mais brancos já nas primeiras sessões.',
    icon: Sparkles,
    gridClass: 'col-span-1 row-span-1 order-1',
    bgClass: 'bg-white text-[#1A3C34] shadow-sm',
    iconClass: 'bg-[#E8F5F3] text-[#3DBFAB]',
    descClass: 'text-black/60'
  },
  { 
    id: 'ortodontia',
    title: 'Ortodontia', 
    desc: 'Alinhamento com conforto e discrição.',
    icon: Zap,
    gridClass: 'col-span-1 row-span-1 order-2',
    bgClass: 'bg-[#E8F5F3] text-[#1A3C34]',
    iconClass: 'bg-white text-[#3DBFAB]',
    descClass: 'text-[#1A3C34]/70'
  },
  { 
    id: 'implantes',
    title: 'Implantes', 
    desc: 'Reposição fixa com estética e segurança.',
    icon: Shield,
    gridClass: 'col-span-1 row-span-1 order-3',
    bgClass: 'bg-white text-[#1A3C34] shadow-sm',
    iconClass: 'bg-[#E8F5F3] text-[#3DBFAB]',
    descClass: 'text-black/60'
  },
  { 
    id: 'endodontia',
    title: 'Endodontia', 
    desc: 'Tratamento preciso, rápido e confortável.',
    icon: Star,
    gridClass: 'col-span-1 row-span-1 order-4',
    bgClass: 'bg-white text-[#1A3C34] shadow-sm',
    iconClass: 'bg-[#E8F5F3] text-[#3DBFAB]',
    descClass: 'text-black/60'
  },
  { 
    id: 'humanizado',
    title: 'Atendimento Humanizado', 
    desc: 'Cuidado especial para quem sente medo ou ansiedade.',
    icon: Heart,
    gridClass: 'col-span-1 row-span-1 order-5',
    bgClass: 'bg-[#3DBFAB] text-white shadow-md',
    iconClass: 'bg-white/20 text-white',
    descClass: 'text-white/90'
  },
]

const differentials = [
  'Atendimento realmente individualizado',
  'Tecnologia que reduz dor e tempo de tratamento',
  'Ambiente pensado para seu conforto',
  'Você entende cada etapa do tratamento',
]
</script>

<template>
  <section id="servicos" class="py-24 relative overflow-hidden" style="background: #F7FAFA;">

    <!-- Background effects -->
    <div class="absolute top-[-10%] left-[-10%] w-[40%] h-[40%] rounded-full blur-[120px] opacity-40 pointer-events-none"
      style="background: #3DBFAB;"></div>
    <div class="absolute bottom-[-10%] right-[-5%] w-[30%] h-[40%] rounded-full blur-[100px] opacity-10 pointer-events-none"
      style="background: #1A3C34;"></div>

    <div class="container mx-auto px-6 md:px-12 relative z-10 max-w-7xl">

      <!-- Header -->
      <div class="text-center max-w-2xl mx-auto mb-16">
        <div class="flex items-center justify-center gap-3 mb-4">
          <div class="w-8 h-px" style="background: #3DBFAB;"></div>
          <span class="text-[10px] font-bold tracking-[0.4em] uppercase" style="color: #3DBFAB;">
            Nossas Especialidades
          </span>
          <div class="w-8 h-px" style="background: #3DBFAB;"></div>
        </div>
        
        <h2 class="font-bold text-4xl md:text-5xl mb-6 leading-tight" 
            style="color: #1A3C34; font-family: 'Georgia', serif;">
          Arte e ciência para o seu <span class="italic font-light" style="color: #3DBFAB;">sorriso.</span>
        </h2>

        <p class="text-base leading-relaxed" style="color: rgba(26,60,52,0.6);">
          Tratamentos modernos, atendimento próximo e resultados que você percebe no espelho — e na sua confiança.
        </p>
      </div>

      <!-- Bento Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 auto-rows-[minmax(180px,auto)] gap-4 md:gap-6 mb-12">
        
        <div v-for="service in services" :key="service.id"
          class="group cursor-pointer rounded-[2rem] p-8 flex flex-col justify-between transition-all duration-500 hover:-translate-y-1 hover:shadow-[0_20px_50px_-10px_rgba(26,60,52,0.15)] relative overflow-hidden"
          :class="[service.gridClass, service.bgClass]">
          
          <div v-if="service.id === 'estetica'" 
               class="absolute inset-0 bg-gradient-to-br from-white/5 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500">
          </div>

          <div class="relative z-10">
            <div class="w-14 h-14 rounded-2xl flex items-center justify-center mb-6 transition-transform duration-500 group-hover:scale-110 group-hover:rotate-6"
              :class="service.iconClass">
              <component :is="service.icon" class="w-6 h-6" />
            </div>
            
            <h3 class="text-2xl font-bold mb-3 tracking-tight"
                :style="service.id === 'estetica' ? 'font-family: \'Georgia\', serif; font-size: 2.25rem;' : ''">
              {{ service.title }}
            </h3>
            
            <p class="text-sm leading-relaxed font-medium" :class="service.descClass">
              {{ service.desc }}
            </p>
          </div>
          
          <!-- CTA dentro do card principal -->
          <div v-if="service.id === 'estetica'" class="relative z-10 mt-8 flex justify-between items-center">
            <span class="text-sm text-white/70">Saiba mais</span>
            <div class="w-10 h-10 rounded-full bg-[#3DBFAB] flex items-center justify-center text-white transition-transform duration-300 group-hover:translate-x-2">
              →
            </div>
          </div>

        </div>

      </div>

      <!-- CTA principal -->
      <div class="text-center mb-16">
        <button class="px-10 py-4 rounded-full font-semibold text-white transition-all duration-300 hover:scale-105 hover:shadow-lg"
          style="background:#1A3C34;">
          Agendar avaliação
        </button>
      </div>

      <!-- Diferenciais -->
      <div class="bg-white rounded-[2rem] p-8 md:p-10 shadow-[0_20px_40px_-15px_rgba(26,60,52,0.05)] flex flex-col lg:flex-row items-center justify-between gap-8">
        
        <div class="lg:w-1/3 text-center lg:text-left">
          <h3 class="text-xl font-bold" style="color: #1A3C34; font-family: 'Georgia', serif;">
            Por que nossos pacientes nos escolhem?
          </h3>
          <p class="text-xs mt-2" style="color: rgba(26,60,52,0.5);">
            Experiência, cuidado e resultado real.
          </p>
        </div>

        <div class="lg:w-2/3 w-full grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div v-for="diff in differentials" :key="diff"
            class="flex items-center gap-3 p-4 rounded-xl bg-[#F7FAFA] transition-all hover:bg-[#E8F5F3] hover:scale-[1.02]">
            
            <CheckCircle2 class="w-5 h-5 shrink-0" style="color: #3DBFAB;" />
            <p class="text-sm font-semibold" style="color: #1A3C34;">
              {{ diff }}
            </p>
          </div>
        </div>

      </div>

    </div>
  </section>
</template>
```
