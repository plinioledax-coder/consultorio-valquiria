<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import { Menu, X } from 'lucide-vue-next'

const isScrolled = ref(false)
const isMenuOpen = ref(false)

const checkScroll = () => { isScrolled.value = window.scrollY > 40 }
const closeMenu = () => { isMenuOpen.value = false }

watch(isMenuOpen, (val) => {
  document.body.style.overflow = val ? 'hidden' : ''
})

onMounted(() => window.addEventListener('scroll', checkScroll))
onUnmounted(() => {
  window.removeEventListener('scroll', checkScroll)
  document.body.style.overflow = ''
})

// --- Novo link 'Localização' adicionado aqui ---
const links = [
  { label: 'Sobre', href: '#sobre' },
  { label: 'Serviços', href: '#servicos' },
  { label: 'Depoimentos', href: '#depoimentos' },
  { label: 'Localização', href: '#localizacao' },
  { label: 'Contato', href: '#contato' },
]
</script>

<template>
  <nav class="fixed top-0 left-0 right-0 z-50 transition-all duration-400" :class="isScrolled || isMenuOpen
    ? 'py-4 bg-white border-b shadow-sm'
    : 'py-6 bg-transparent border-none'" style="border-color: rgba(61,191,171,0.15);">

    <div class="container mx-auto px-8 flex items-center justify-between">

      <a href="#" @click="closeMenu" class="flex flex-col leading-none z-50">
        <span class="text-xl font-bold tracking-widest uppercase transition-colors duration-300"
          :style="isScrolled || isMenuOpen ? 'color: #1A3C34;' : 'color: #1A3C34;'"
          style="font-family: 'Georgia', serif;">
          VG
        </span>
        <span class="text-[8px] tracking-[0.4em] uppercase mt-1" style="color: #3DBFAB;">
          Odontologia
        </span>
      </a>

      <div class="hidden md:flex items-center gap-8">
        <a v-for="link in links" :key="link.label" :href="link.href"
          class="nav-link text-[11px] font-semibold tracking-[0.2em] uppercase transition-colors duration-300"
          :style="isScrolled ? 'color: rgba(26,60,52,0.6);' : 'color: rgba(26,60,52,0.55);'">
          {{ link.label }}
        </a>

        <a href="#contato"
          class="px-6 py-2.5 text-[10px] font-bold tracking-[0.25em] uppercase text-white transition-all duration-300 hover:shadow-md hover:-translate-y-px"
          style="background: #3DBFAB;" onmouseover="this.style.background='#2AA898';"
          onmouseout="this.style.background='#3DBFAB';">
          Agendar
        </a>
      </div>

      <button @click="isMenuOpen = !isMenuOpen" class="md:hidden z-50 transition-colors duration-300 focus:outline-none"
        :style="isMenuOpen ? 'color: #3DBFAB;' : 'color: #1A3C34;'">
        <X v-if="isMenuOpen" class="w-6 h-6" />
        <Menu v-else class="w-6 h-6" />
      </button>
    </div>

    <Transition name="menu">
      <div v-if="isMenuOpen" class="fixed inset-0 z-40 flex flex-col justify-center items-center bg-white">

        <div class="absolute left-0 top-0 h-full w-[3px]"
          style="background: linear-gradient(to bottom, transparent, #3DBFAB 20%, #3DBFAB 80%, transparent);">
        </div>

        <div class="text-center space-y-8">
          <div class="mb-8">
            <span class="text-3xl font-bold tracking-widest"
              style="color: #1A3C34; font-family: 'Georgia', serif;">VG</span>
            <p class="text-[9px] tracking-[0.4em] uppercase mt-1" style="color: #3DBFAB;">Odontologia</p>
          </div>

          <div class="flex flex-col gap-6">
            <a v-for="link in links" :key="link.label" :href="link.href" @click="closeMenu"
              class="text-2xl font-light tracking-[0.15em] uppercase transition-colors duration-200"
              style="color: rgba(26,60,52,0.7); font-family: 'Georgia', serif;"
              onmouseover="this.style.color='#3DBFAB';" onmouseout="this.style.color='rgba(26,60,52,0.7)';">
              {{ link.label }}
            </a>

            <a href="#contato" @click="closeMenu"
              class="mt-4 inline-block px-10 py-3 text-sm font-bold tracking-[0.3em] uppercase text-white transition-all duration-300"
              style="background: #3DBFAB;" onmouseover="this.style.background='#2AA898';"
              onmouseout="this.style.background='#3DBFAB';">
              Agendar Consulta
            </a>
          </div>
        </div>

        <div class="absolute bottom-8 text-[9px] uppercase tracking-[0.4em]" style="color: rgba(26,60,52,0.25);">
          CRO/BA · Valquíria Gomes
        </div>
      </div>
    </Transition>
  </nav>
</template>

<style scoped>
.nav-link {
  position: relative;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -3px;
  left: 0;
  width: 0;
  height: 1.5px;
  background: #3DBFAB;
  transition: width 0.28s ease;
}

.nav-link:hover {
  color: #3DBFAB !important;
}

.nav-link:hover::after {
  width: 100%;
}

.menu-enter-active,
.menu-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}

.menu-enter-from,
.menu-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>