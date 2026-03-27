```vue
<script setup>
import { Quote, Star } from 'lucide-vue-next'

const testimonials = [
  {
    id: 1,
    text: 'A Dra. Valquíria transformou meu sorriso e minha autoestima. O clareamento ficou incrível e o atendimento foi muito acolhedor. Me sinto uma pessoa nova!',
    author: 'Ana Paula Souza',
    role: 'Clareamento Dental',
    image: 'https://images.unsplash.com/photo-1544005313-94ddf0286df2?q=80&w=150&h=150&auto=format&fit=crop',
  },
  {
    id: 2,
    text: 'Tinha muito medo de dentista e a Dra. Valquíria foi extremamente paciente e cuidadosa. Fiz o tratamento de canal sem nenhuma dor. Recomendo a todos!',
    author: 'Roberto Andrade',
    role: 'Endodontia',
    image: 'https://images.unsplash.com/photo-1500648767791-00dcc994a43e?q=80&w=150&h=150&auto=format&fit=crop',
  },
  {
    id: 3,
    text: 'Coloquei o implante há seis meses e ficou perfeito. A Dra. Valquíria acompanhou todo o processo com muita atenção. Estrutura moderna e atendimento de primeira!',
    author: 'Fernanda Lima',
    role: 'Implante Dental',
    image: 'https://images.unsplash.com/photo-1580489944761-15a19d654956?q=80&w=150&h=150&auto=format&fit=crop',
  },
]
</script>

<template>
  <section id="depoimentos" class="py-28 relative overflow-hidden" style="background: #0F2F2B;">

    <!-- Glow background -->
    <div class="absolute top-[-10%] left-[-10%] w-[40%] h-[40%] rounded-full blur-[120px] opacity-20 pointer-events-none"
      style="background: #3DBFAB;"></div>

    <div class="absolute bottom-[-10%] right-[-5%] w-[30%] h-[40%] rounded-full blur-[100px] opacity-10 pointer-events-none"
      style="background: #ffffff;"></div>

    <div class="container mx-auto px-6 relative z-10">

      <!-- Header -->
      <div class="text-center mb-20">
        <div class="flex items-center justify-center gap-3 mb-5">
          <div class="h-px w-10 bg-[#3DBFAB]"></div>
          <span class="text-[#3DBFAB] text-[10px] font-bold tracking-[0.4em] uppercase">Depoimentos</span>
          <div class="h-px w-10 bg-[#3DBFAB]"></div>
        </div>

        <h2 class="text-4xl md:text-5xl font-bold text-white leading-tight"
            style="font-family: 'Georgia', serif;">
          Sorrisos que
          <span class="italic font-light text-[#3DBFAB]">já foram transformados.</span>
        </h2>

        <p class="mt-5 text-lg max-w-xl mx-auto text-white/60">
          Resultados reais que vão além da estética — confiança, conforto e qualidade de vida.
        </p>
      </div>

      <!-- Cards -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">

        <div v-for="item in testimonials" :key="item.id"
          class="group p-8 rounded-3xl bg-white/5 backdrop-blur-md border border-white/10 hover:border-[#3DBFAB]/40 hover:-translate-y-1 hover:shadow-[0_20px_60px_-15px_rgba(0,0,0,0.6)] transition-all duration-500 flex flex-col relative overflow-hidden">

          <!-- Glow hover -->
          <div class="absolute inset-0 opacity-0 group-hover:opacity-100 transition duration-500"
               style="background: radial-gradient(circle at top left, rgba(61,191,171,0.15), transparent 60%);">
          </div>

          <Quote class="absolute top-6 right-6 w-10 h-10 rotate-180 text-white/10" />

          <div class="flex gap-1 mb-6">
            <Star v-for="n in 5" :key="n"
              class="w-4 h-4 text-[#3DBFAB] fill-[#3DBFAB]" />
          </div>

          <p class="text-base leading-relaxed mb-8 text-white/70 grow">
            "{{ item.text }}"
          </p>

          <div class="flex items-center gap-4 pt-6 mt-auto border-t border-white/10">
            <img :src="item.image" :alt="item.author"
              class="w-12 h-12 rounded-full object-cover border-2 border-white/20 group-hover:border-[#3DBFAB] transition-colors">
            
            <div>
              <p class="text-sm font-bold text-white tracking-wide">
                {{ item.author }}
              </p>
              <span class="text-[10px] uppercase tracking-[0.2em] font-semibold text-[#3DBFAB] block mt-0.5">
                {{ item.role }}
              </span>
            </div>
          </div>

        </div>

      </div>

      <!-- CTA leve -->
      <div class="text-center mt-16">
        <p class="text-white/50 text-sm mb-4">
          Quer viver essa experiência também?
        </p>
        <button class="px-8 py-3 rounded-full font-semibold text-[#0F2F2B] bg-[#3DBFAB] hover:scale-105 transition">
          Agendar avaliação
        </button>
      </div>

    </div>
  </section>
</template>
```
