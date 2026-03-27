```vue id="hero-refinado"
<script setup>
import { ref, onMounted } from 'vue'
import { ArrowRight, ChevronDown } from 'lucide-vue-next'

const scrollTo = (id) => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}

const loaded = ref(false)
onMounted(() => {
  setTimeout(() => { loaded.value = true }, 100)
})
</script>

<template>
  <header class="relative w-full min-h-screen overflow-hidden">

    <!-- IMAGEM -->
    <div class="absolute inset-0 z-0">
      <img
        src="https://images.unsplash.com/photo-1588776814546-daab30f310ce?auto=format&fit=crop&q=80&w=1800"
        alt=""
        aria-hidden="true"
        class="w-full h-full object-cover object-center"
      />

      <!-- Overlay refinado -->
      <div class="absolute inset-0"
        style="background: linear-gradient(
          105deg,
          rgba(255,255,255,0.98) 0%,
          rgba(255,255,255,0.95) 25%,
          rgba(255,255,255,0.75) 50%,
          rgba(255,255,255,0.15) 75%,
          rgba(255,255,255,0.00) 100%
        );">
      </div>
    </div>

    <!-- Linha lateral -->
    <div class="absolute left-0 top-0 h-full w-[3px] z-20"
      style="background: linear-gradient(to bottom, transparent, #3DBFAB 15%, #3DBFAB 85%, transparent);">
    </div>

    <!-- Conteúdo -->
    <div class="relative z-10 min-h-screen flex flex-col justify-center px-10 md:px-20 lg:px-28 pt-28 pb-20">
      <div class="max-w-lg tracking-tight" :class="loaded ? 'content-in' : 'content-out'">

        <!-- Tag -->
        <div class="tag flex items-center gap-3 mb-7">
          <div class="w-6 h-px bg-[#3DBFAB]"></div>
          <span class="text-[10px] font-bold tracking-[0.45em] uppercase text-[#3DBFAB]">
            CRO/BA · Odontologia
          </span>
        </div>

        <!-- Headline -->
        <h1 class="headline font-bold mb-6 leading-[1.08]"
          style="color: #1A3C34; font-family: 'Georgia', serif; font-size: clamp(2.6rem, 5.5vw, 4.8rem);">
          Sorrisos que<br>
          <span class="italic font-light text-[#3DBFAB]">transformam vidas.</span>
        </h1>

        <!-- Subtítulo -->
        <p class="subtitle text-base lg:text-lg leading-relaxed mb-10 max-w-md"
          style="color: rgba(26,60,52,0.6);">
          Odontologia moderna, humanizada e personalizada — para você sorrir com confiança todos os dias.
        </p>

        <!-- CTAs -->
        <div class="ctas flex flex-wrap gap-4 mb-10">

          <!-- Primário -->
          <button
            @click="scrollTo('contato')"
            class="group flex items-center gap-3 px-9 py-4 text-[11px] font-bold tracking-[0.25em] uppercase text-white transition-all duration-300 hover:-translate-y-1 hover:scale-[1.02] hover:bg-[#2AA898] hover:shadow-[0_8px_28px_rgba(61,191,171,0.42)]"
            style="background:#3DBFAB; box-shadow:0 6px 24px rgba(61,191,171,0.32);">
            
            Agendar Consulta
            <ArrowRight class="w-4 h-4 group-hover:translate-x-1.5 transition-transform" />
          </button>

          <!-- Secundário -->
          <button
            @click="scrollTo('servicos')"
            class="px-8 py-4 text-[11px] font-bold tracking-[0.25em] uppercase transition-all duration-300 border hover:border-[#3DBFAB] hover:text-[#3DBFAB]"
            style="color: #1A3C34; border-color: rgba(26,60,52,0.18);">
            
            Ver Serviços
          </button>
        </div>

        <!-- Badges -->
        <div class="badges flex flex-wrap gap-5 pt-8 border-t" style="border-color: rgba(26,60,52,0.1);">
          <div v-for="b in ['+10 anos de experiência', 'CRO/BA Registrada', 'Atendimento Humanizado']"
            :key="b" class="flex items-center gap-2">
            
            <div class="w-1.5 h-1.5 rounded-full bg-[#3DBFAB]"></div>
            <span class="text-[11px] font-semibold" style="color: rgba(26,60,52,0.55);">
              {{ b }}
            </span>
          </div>
        </div>

      </div>
    </div>

    <!-- Card flutuante -->
    <div class="absolute bottom-20 right-12 z-20 hidden lg:block stat-float">
      <div class="bg-white/90 backdrop-blur-md shadow-2xl p-6 border-l-4"
        style="border-color: #3DBFAB; min-width: 190px;">
        
        <p class="text-5xl font-bold leading-none mb-2"
          style="color: #1A3C34; font-family: 'Georgia', serif;">
          98%
        </p>

        <p class="text-[10px] uppercase tracking-[0.25em] font-semibold"
          style="color: rgba(26,60,52,0.45);">
          Pacientes satisfeitos
        </p>
      </div>
    </div>

    <!-- Scroll -->
    <button @click="scrollTo('sobre')"
      class="absolute bottom-7 left-1/2 -translate-x-1/2 z-20 flex flex-col items-center gap-1 opacity-50 hover:opacity-100 transition-opacity">
      
      <span class="text-[9px] tracking-[0.4em] uppercase text-[#1A3C34]">
        Deslize
      </span>
      <ChevronDown class="w-4 h-4 animate-bounce text-[#3DBFAB]" />
    </button>

  </header>
</template>

<style scoped>
.content-out .tag,
.content-out .headline,
.content-out .subtitle,
.content-out .ctas,
.content-out .badges {
  opacity: 0;
  transform: translateY(20px);
}

.content-in .tag,
.content-in .headline,
.content-in .subtitle,
.content-in .ctas,
.content-in .badges {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 0.65s ease, transform 0.65s ease;
}

.content-in .tag      { transition-delay: 0.05s; }
.content-in .headline { transition-delay: 0.18s; }
.content-in .subtitle { transition-delay: 0.32s; }
.content-in .ctas     { transition-delay: 0.46s; }
.content-in .badges   { transition-delay: 0.60s; }

.stat-float {
  animation: floatUp 0.7s 0.85s ease both;
}

@keyframes floatUp {
  from { opacity: 0; transform: translateY(14px); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>
```
