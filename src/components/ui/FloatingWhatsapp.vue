<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const phone = '557192128914'
const message = encodeURIComponent('Olá Dra. Valquíria! Visitei seu site e gostaria de agendar uma consulta.')
const link = `https://wa.me/${phone}?text=${message}`

const visible = ref(false)
const isDarkBackground = ref(false)

let scrollTimeout = null

const handleScroll = () => {
  visible.value = window.scrollY > 100
  
  if (!scrollTimeout) {
    scrollTimeout = setTimeout(() => {
      detectBackground()
      scrollTimeout = null
    }, 150)
  }
}

const detectBackground = () => {
  if (!visible.value) return

  const x = window.innerWidth - 40
  const y = window.innerHeight - 110 
  
  const el = document.elementFromPoint(x, y)
  if (!el) return

  const bg = window.getComputedStyle(el).backgroundColor
  if (bg === 'rgba(0, 0, 0, 0)' || bg === 'transparent') return

  const rgb = bg.match(/\d+/g)
  if (!rgb || rgb.length < 3) return

  const [r, g, b] = rgb.map(Number)
  const luminance = (0.299 * r + 0.587 * g + 0.114 * b)

  isDarkBackground.value = luminance < 128
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
  window.addEventListener('resize', detectBackground)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('resize', detectBackground)
  if (scrollTimeout) clearTimeout(scrollTimeout)
})
</script>

<template>
  <transition name="fade-slide">
    <a
      v-if="visible"
      :href="link"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Falar com Dra. Valquíria via WhatsApp"
      class="group fixed bottom-8 right-8 z-50 flex items-center justify-center w-14 h-14
      transition-all duration-500 hover:scale-110 hover:-translate-y-1 shadow-2xl border rounded-full"
      :class="[
        isDarkBackground
          ? 'bg-white text-[#1A3C34] border-white/20 hover:text-[#25D366]'
          : 'bg-[#1A3C34] text-white border-[#1A3C34]/40 hover:bg-[#25D366] hover:border-[#25D366]'
      ]"
    >

      <span
        class="absolute inset-0 rounded-full opacity-0 group-hover:opacity-100 transition duration-500"
        :class="isDarkBackground ? 'bg-white/20' : 'bg-[#25D366]/30'"
        style="transform: scale(1.5); pointer-events: none;"
      />

      <svg 
        xmlns="http://www.w3.org/2000/svg" 
        viewBox="0 0 24 24" 
        class="w-7 h-7 relative transition-colors duration-300" 
        fill="currentColor"
      >
        <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51a12.8 12.8 0 0 0-.57-.01c-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0 0 12.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 0 0 5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 0 0-3.48-8.413Z"/>
      </svg>

      <span
        class="absolute right-16 whitespace-nowrap text-[10px] tracking-[0.2em] uppercase px-4 py-2 font-bold shadow-lg border
        opacity-0 translate-x-4 group-hover:opacity-100 group-hover:translate-x-0 transition-all duration-300 rounded-md pointer-events-none"
        :class="[
          isDarkBackground
            ? 'bg-white text-[#1A3C34] border-white/20'
            : 'bg-[#1A3C34] text-white border-[#1A3C34]/40'
        ]"
      >
        Fale com a Dra.
      </span>

    </a>
  </transition>
</template>

<style scoped>
.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.fade-slide-enter-from,
.fade-slide-leave-to {
  opacity: 0;
  transform: translateY(20px) scale(0.5);
}
</style>