```vue id="aboutrefinado"
<script setup>
import { GraduationCap, Sparkles } from 'lucide-vue-next'

const profile = {
  name: 'Valquíria Gomes',
  role: 'Cirurgiã-Dentista · CRO/BA',
  cro: 'CRO/BA Nº XXXXX',
  bio: [
    'Olá! Sou a Dra. Valquíria, dentista apaixonada por transformar sorrisos e pela saúde bucal de cada paciente.',
    'Acredito que a odontologia vai além do tratamento — é sobre autoestima e qualidade de vida.',
    'Atuo com diagnóstico preciso, linguagem clara e tratamentos modernos, sempre com atenção individualizada.',
  ],
  quote: 'Cuido do seu sorriso com a mesma dedicação que eu cuidaria do meu.',
  specialties: ['Clareamento Dental', 'Ortodontia', 'Implantes', 'Estética Dental', 'Endodontia', 'Dentística'],
}
</script>

<template>
  <section id="sobre" class="py-24 relative overflow-hidden" style="background: #F4FAFA;">

    <!-- subtle divider -->
    <div class="absolute top-0 left-0 w-full h-px"
      style="background: linear-gradient(to right, transparent, #4DB8A840, transparent);">
    </div>

    <!-- grid texture -->
    <div class="absolute inset-0 opacity-[0.02] pointer-events-none"
      style="background-image: repeating-linear-gradient(0deg, transparent, transparent 60px, #4DB8A8 60px, #4DB8A8 61px), repeating-linear-gradient(90deg, transparent, transparent 60px, #4DB8A8 60px, #4DB8A8 61px);">
    </div>

    <div class="container mx-auto px-6 relative z-10">
      <div class="flex flex-col lg:flex-row gap-16 items-center justify-center">

        <!-- IMAGE -->
        <div class="w-full lg:w-2/5 max-w-md relative group shrink-0">

          <!-- glow -->
          <div
            class="absolute inset-0 bg-[#4DB8A8]/10 blur-2xl scale-110 opacity-0 group-hover:opacity-100 transition duration-500">
          </div>

          <!-- frame -->
          <div
            class="absolute inset-0 border border-teal/30 translate-x-4 translate-y-4 transition-transform duration-500 group-hover:translate-x-6 group-hover:translate-y-6">
          </div>

          <div class="relative w-full aspect-[3/4] overflow-hidden shadow-2xl"
            style="clip-path: polygon(0 0, 100% 0, 100% 92%, 92% 100%, 0 100%);">

            <img src="../../../public/images/valquiria.png"
              alt="Dra. Valquíria Gomes"
              class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105">

            <!-- overlay refined -->
            <div class="absolute inset-0"
              style="background: linear-gradient(to top, rgba(13,59,74,0.35), transparent 70%);">
            </div>
          </div>

          <!-- badge -->
          <div
            class="absolute bottom-8 -right-6 text-white p-3 shadow-xl border-l-2 flex items-center gap-3 backdrop-blur-md"
            style="background: rgba(10,84,112,0.9); border-color: #4DB8A8;">

            <GraduationCap class="w-5 h-5 text-[#7DD9CC]" />

            <div>
              <p class="font-display font-bold text-[10px] tracking-widest uppercase text-white">
                Especialista
              </p>
              <p class="text-[10px] uppercase tracking-wide mt-0.5 text-[#7DD9CC]">
                Estética Dental
              </p>
            </div>
          </div>
        </div>

        <!-- TEXT -->
        <div class="w-full lg:w-1/2 max-w-xl space-y-8">

          <!-- heading -->
          <div>
            <div class="flex items-center gap-3 mb-4">
              <div class="h-px w-10 bg-teal"></div>
              <span class="text-teal text-[10px] font-bold tracking-[0.4em] uppercase">Sobre</span>
            </div>

            <h2 class="font-display text-5xl lg:text-6xl font-bold mb-2 leading-tight text-[#0D3B4A]">
              Dra. {{ profile.name }}
            </h2>

            <p class="text-sm tracking-[0.25em] uppercase font-semibold text-[#4DB8A8]">
              {{ profile.role }}
            </p>
          </div>

          <!-- bio -->
          <div class="space-y-5 leading-relaxed text-base lg:text-lg text-[rgba(13,59,74,0.65)]">
            <p class="font-medium text-[#0D3B4A]">
              {{ profile.bio[0] }}
            </p>
            <p>{{ profile.bio[1] }}</p>
            <p>{{ profile.bio[2] }}</p>
          </div>

          <!-- quote -->
          <div class="relative pl-6 py-4 border-l-2" style="border-color: rgba(77,184,168,0.3);">

            <p class="font-display italic text-2xl leading-relaxed text-[#0D3B4A]">
              <Sparkles class="inline w-4 h-4 mb-1 mr-2 text-[#4DB8A8]" />
              "{{ profile.quote }}"
            </p>
          </div>

          <!-- CRO -->
          <div class="inline-block px-4 py-2 border text-[10px] font-bold tracking-[0.3em] uppercase"
            style="border-color: rgba(77,184,168,0.3); color: rgba(13,59,74,0.5);">
            {{ profile.cro }}
          </div>

          <!-- specialties -->
          <div class="pt-2">
            <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-4" style="color: rgba(13,59,74,0.4);">
              Áreas de Especialização
            </p>

            <div class="flex flex-wrap gap-2">
              <span v-for="spec in profile.specialties" :key="spec" class="px-4 py-2 border text-xs font-semibold tracking-wider uppercase transition-all duration-300 cursor-default
                       hover:bg-[#4DB8A8] hover:text-white hover:border-[#4DB8A8]"
                style="border-color: rgba(13,59,74,0.1); color: #0D3B4A;">
                {{ spec }}
              </span>
            </div>
          </div>

        </div>
      </div>
    </div>
  </section>
</template>
```
