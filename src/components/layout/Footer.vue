<script setup>
import { ArrowUp, Instagram, Mail, MapPin, MessageCircle } from 'lucide-vue-next'

const currentYear = new Date().getFullYear()

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <footer id="footer" class="text-white relative overflow-hidden bg-[#071E28] border-t border-white/10">

    <!-- linha topo -->
    <div class="absolute top-0 left-0 w-full h-px bg-gradient-to-r from-transparent via-[#4DB8A850] to-transparent"></div>

    <!-- pattern -->
    <div class="absolute inset-0 opacity-[0.03] pointer-events-none
      bg-[repeating-linear-gradient(0deg,transparent,transparent_60px,#4DB8A8_60px,#4DB8A8_61px)]">
    </div>

    <div class="container mx-auto px-6 py-16">
      <div class="grid grid-cols-1 md:grid-cols-12 gap-10 md:gap-12">

        <!-- Brand -->
        <div class="md:col-span-5 space-y-6 max-w-sm">
          <a href="#" @click.prevent="scrollToTop" class="inline-block group">
            <span class="font-display text-2xl font-bold tracking-[0.1em] uppercase text-white">
              Valquíria Gomes
            </span>
            <span class="block text-[10px] tracking-[0.35em] uppercase mt-1 text-[#4DB8A8]/80">
              Odontologia Estética & Humanizada
            </span>
          </a>

          <p class="text-sm text-white/50 leading-relaxed">
            Odontologia humanizada com tecnologia e excelência. Cada sorriso, uma história. Cada paciente, uma prioridade.
          </p>

          <div class="inline-block px-4 py-2 border text-[10px] font-bold tracking-[0.3em] uppercase
            border-[#4DB8A830] text-[#4DB8A8]/70">
            CRO/BA Nº XXXXX
          </div>

          <!-- CTA -->
          <div class="pt-2">
            <a href="https://wa.me/5571999999999" target="_blank"
              class="inline-block px-6 py-3 text-xs font-bold tracking-widest uppercase border
              border-[#4DB8A840] text-[#4DB8A8] transition-all
              hover:bg-[#4DB8A8] hover:text-[#071E28]">
              Agendar pelo WhatsApp
            </a>
          </div>

          <!-- Social -->
          <div class="flex items-center gap-3 pt-2">
            <a href="https://instagram.com/" target="_blank"
              class="w-10 h-10 flex items-center justify-center border border-white/10 text-white/50
              transition-all hover:border-[#4DB8A8] hover:text-[#4DB8A8]">
              <Instagram class="w-4 h-4" />
            </a>

            <a href="https://wa.me/5571999999999" target="_blank"
              class="w-10 h-10 flex items-center justify-center border border-white/10 text-white/50
              transition-all hover:border-[#4DB8A8] hover:text-[#4DB8A8]">
              <MessageCircle class="w-4 h-4" />
            </a>
          </div>
        </div>

        <!-- Menu -->
        <div class="md:col-span-3 space-y-5">
          <h3 class="text-[11px] font-bold uppercase tracking-[0.35em] text-[#4DB8A8]">
            Menu
          </h3>

          <ul class="space-y-3 text-sm text-white/50">
            <li><a href="#sobre" class="transition-colors hover:text-[#4DB8A8]">Sobre</a></li>
            <li><a href="#servicos" class="transition-colors hover:text-[#4DB8A8]">Serviços</a></li>
            <li><a href="#depoimentos" class="transition-colors hover:text-[#4DB8A8]">Depoimentos</a></li>
            <li><a href="#contato" class="transition-colors hover:text-[#4DB8A8]">Agendar Consulta</a></li>
          </ul>
        </div>

        <!-- Contato -->
        <div class="md:col-span-4 space-y-5">
          <h3 class="text-[11px] font-bold uppercase tracking-[0.35em] text-[#4DB8A8]">
            Contato
          </h3>

          <ul class="space-y-4 text-sm text-white/50">
            <li class="flex items-start gap-3">
              <MapPin class="w-4 h-4 mt-0.5 shrink-0 text-[#4DB8A8]/70" />
              <span>
                Salvador – BA<br>
                Atendimento com hora marcada<br>
                Região Metropolitana
              </span>
            </li>

            <li class="flex items-center gap-3">
              <Mail class="w-4 h-4 shrink-0 text-[#4DB8A8]/70" />
              <a href="mailto:contato@valquiriagomes.com.br"
                class="transition-colors hover:text-[#4DB8A8]">
                contato@valquiriagomes.com.br
              </a>
            </li>

            <li class="flex items-center gap-3">
              <MessageCircle class="w-4 h-4 shrink-0 text-[#4DB8A8]/70" />
              <a href="https://wa.me/5571999999999" target="_blank"
                class="transition-colors hover:text-[#4DB8A8]">
                (71) 99999-9999
              </a>
            </li>
          </ul>
        </div>

      </div>
    </div>

    <!-- Bottom -->
    <div class="border-t border-white/5">
      <div class="container mx-auto px-6 py-6 flex flex-col md:flex-row justify-between items-center gap-4">

        <p class="text-[11px] text-white/30 tracking-wider text-center md:text-left">
          © {{ currentYear }} Valquíria Gomes Odontologia. Todos os direitos reservados.
        </p>

        <button @click="scrollToTop"
          class="group flex items-center gap-2 text-[10px] uppercase font-bold text-white/30
          tracking-widest transition-colors hover:text-[#4DB8A8]">
          Topo
          <ArrowUp class="w-3.5 h-3.5 transition-transform group-hover:-translate-y-1" />
        </button>

      </div>
    </div>

  </footer>
</template>