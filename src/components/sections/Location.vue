<script setup>
import { MapPin, Clock, Phone, Car } from 'lucide-vue-next'

const info = {
    address: 'Caminho de Areia, Salvador – BA',
    cep: 'CEP 40440-360',
    phone: '(71) 99999-9999',
    hours: [
        { day: 'Segunda a Sexta', time: '08h às 18h' },
        { day: 'Sábado', time: '08h às 12h' },
        { day: 'Domingo', time: 'Fechado' },
    ],
    parking: 'Estacionamento nas proximidades',
    transit: 'Junto ao Lanches Jóia',
    // Iframe atualizado para apontar para o local solicitado
    mapSrc: 'https://maps.google.com/maps?q=Lanches%20J%C3%B3ia,%20Caminho%20de%20Areia,%20Salvador,%20BA&t=&z=15&ie=UTF8&iwloc=&output=embed',
}
</script>

<template>
    <section id="localizacao" class="relative overflow-hidden" style="background: #F7FAFA;">

        <div class="absolute top-0 left-0 right-0 h-px"
            style="background: linear-gradient(to right, transparent, rgba(61,191,171,0.3), transparent);">
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2">

            <div class="relative flex flex-col justify-center px-6 md:px-12 py-12 z-10">

                <div class="absolute left-0 top-0 h-full w-[3px]"
                    style="background: linear-gradient(to bottom, transparent, #3DBFAB 20%, #3DBFAB 80%, transparent);">
                </div>

                <div class="flex items-center gap-3 mb-4">
                    <div class="w-6 h-px" style="background: #3DBFAB;"></div>
                    <span class="text-[10px] font-bold tracking-[0.45em] uppercase" style="color: #3DBFAB;">
                        Onde estamos
                    </span>
                </div>

                <h2 class="font-bold mb-2 leading-tight"
                    style="color: #1A3C34; font-family: 'Georgia', serif; font-size: clamp(1.75rem, 3.5vw, 2.5rem);">
                    Venha nos visitar!
                </h2>
                <p class="text-sm leading-relaxed mb-6 max-w-sm" style="color: rgba(26,60,52,0.65);">
                    Nosso consultório é pensado para oferecer conforto e tranquilidade desde o momento em que você
                    chega.
                </p>

                <div class="flex items-start gap-4 mb-5 pb-5 border-b" style="border-color: rgba(26,60,52,0.08);">
                    <div class="w-9 h-9 flex items-center justify-center flex-shrink-0 rounded-full"
                        style="background: rgba(61,191,171,0.1);">
                        <MapPin class="w-4 h-4" style="color: #3DBFAB;" />
                    </div>
                    <div>
                        <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-1"
                            style="color: rgba(26,60,52,0.4);">Endereço</p>
                        <p class="text-sm font-semibold leading-relaxed" style="color: #1A3C34;">{{ info.address }}</p>
                        <p class="text-xs mt-0.5" style="color: rgba(26,60,52,0.45);">{{ info.cep }}</p>
                    </div>
                </div>

                <div class="flex items-start gap-4 mb-5 pb-5 border-b" style="border-color: rgba(26,60,52,0.08);">
                    <div class="w-9 h-9 flex items-center justify-center flex-shrink-0 rounded-full"
                        style="background: rgba(61,191,171,0.1);">
                        <Clock class="w-4 h-4" style="color: #3DBFAB;" />
                    </div>
                    <div class="w-full">
                        <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-2"
                            style="color: rgba(26,60,52,0.4);">Horários</p>
                        <div class="space-y-1">
                            <div v-for="h in info.hours" :key="h.day" class="flex items-center justify-between text-sm"
                                :style="h.day === 'Domingo' ? 'color: rgba(26,60,52,0.3);' : 'color: #1A3C34;'">
                                <span class="font-medium">{{ h.day }}</span>
                                <span class="font-semibold">{{ h.time }}</span>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="flex items-start gap-3">
                        <div class="w-9 h-9 flex items-center justify-center flex-shrink-0 rounded-full"
                            style="background: rgba(61,191,171,0.1);">
                            <Phone class="w-4 h-4" style="color: #3DBFAB;" />
                        </div>
                        <div>
                            <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-1"
                                style="color: rgba(26,60,52,0.4);">Telefone</p>
                            <a :href="`tel:${info.phone}`" class="text-sm font-semibold transition-colors"
                                style="color: #1A3C34;" onmouseover="this.style.color='#3DBFAB';"
                                onmouseout="this.style.color='#1A3C34';">
                                {{ info.phone }}
                            </a>
                        </div>
                    </div>

                    <div class="flex items-start gap-3">
                        <div class="w-9 h-9 flex items-center justify-center flex-shrink-0 rounded-full"
                            style="background: rgba(61,191,171,0.1);">
                            <Car class="w-4 h-4" style="color: #3DBFAB;" />
                        </div>
                        <div>
                            <p class="text-[10px] font-bold uppercase tracking-[0.3em] mb-1"
                                style="color: rgba(26,60,52,0.4);">Como chegar</p>
                            <p class="text-xs leading-relaxed" style="color: rgba(26,60,52,0.6);">{{ info.parking }}</p>
                            <p class="text-xs mt-0.5 leading-relaxed" style="color: rgba(26,60,52,0.6);">{{ info.transit
                            }}</p>
                        </div>
                    </div>
                </div>

                <div class="mt-8">
                    <a href="https://www.google.com/maps/search/?api=1&query=Lanches+Jóia,+Caminho+de+Areia,+Salvador,+BA"
                        target="_blank"
                        class="inline-flex items-center gap-2.5 px-6 py-3 text-[11px] font-bold tracking-[0.25em] uppercase text-white transition-all duration-300 hover:-translate-y-0.5 hover:shadow-lg"
                        style="background: #3DBFAB;" onmouseover="this.style.background='#2AA898';"
                        onmouseout="this.style.background='#3DBFAB';">
                        <MapPin class="w-3.5 h-3.5" />
                        Abrir no Google Maps
                    </a>
                </div>

            </div>

            <div class="relative min-h-[300px] lg:min-h-full">

                <iframe :src="info.mapSrc" class="absolute inset-0 w-full h-full border-0" allowfullscreen
                    loading="lazy" referrerpolicy="no-referrer-when-downgrade"
                    title="Localização do Consultório Valquíria Gomes"></iframe>

                <div
                    class="absolute top-4 right-4 z-10 bg-white px-4 py-2.5 shadow-md flex items-center gap-2.5 rounded-sm">
                    <div class="w-2 h-2 rounded-full flex-shrink-0" style="background: #3DBFAB;"></div>
                    <span class="text-[10px] font-bold uppercase tracking-wider" style="color: #1A3C34;">
                        Valquíria Gomes
                    </span>
                </div>

            </div>
        </div>

    </section>
</template>