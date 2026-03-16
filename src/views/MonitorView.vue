<template>
  <!-- KPI -->
  <div class="d-flex justify-space-between px-4 align-center py-3 bg-grey-lighten-3 gap-4">
    <v-chip color="deep-orange-darken-3" variant="flat" size="small">
      <strong>{{ registros.length }} ingresados</strong>
    </v-chip>
    <v-chip :color="online ? 'success' : 'error'" variant="tonal" size="small">
      <v-icon start :icon="online ? 'mdi-wifi' : 'mdi-wifi-off'" />
      {{ online ? 'En línea' : 'Sin conexión' }}
    </v-chip>
  </div>

  <v-list class="py-0">
    <template v-for="r in registros" :key="r.id">
      <v-list-item class="pt-2 pb-3">
        <v-list-item-title>{{ r.nombre }}</v-list-item-title>
        <v-list-item-subtitle>{{ r.rut }}</v-list-item-subtitle>
        <template v-slot:append>
          <div class="d-flex flex-column align-end">
            <small class="text-high-emphasis">{{ formatHora(r.timestamp) }}</small>
            <small class="text-high-emphasis opacity-60 text-uppercase">KIT: {{ r.kit ? 'SI' : 'NO' }}</small>
          </div>
        </template>
      </v-list-item>
      <v-divider />
    </template>
  </v-list>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { database } from '@/firebase.js'
import { ref as dbRef, onValue, off } from 'firebase/database'

const registros = ref([])
const online = ref(navigator.onLine)
const registrosRef = dbRef(database, 'registros')

onMounted(() => {
  window.addEventListener('online', () => { online.value = true })
  window.addEventListener('offline', () => { online.value = false })
  onValue(registrosRef, (snap) => {
    const data = snap.val() ?? {}
    registros.value = Object.entries(data)
      .map(([id, v]) => ({ id, ...v }))
      .sort((a, b) => b.timestamp - a.timestamp)
  })
})

onUnmounted(() => {
  off(registrosRef)
})

function formatHora(ts) {
  return new Date(ts).toLocaleTimeString('es-CL', { hour: '2-digit', minute: '2-digit', second: '2-digit' })
}
</script>
