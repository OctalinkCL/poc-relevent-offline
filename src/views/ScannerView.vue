<template>
  <!-- Cámara QR permanente -->
  <EscanerQR @scanned="onQrScanned" style="width: 100%; height: 40vh;" />

  <!-- KPI -->
  <div class="d-flex justify-center align-center py-3 bg-grey-lighten-3">
    <v-chip color="deep-orange-darken-3" variant="flat" size="large">
      <strong>{{ ingresados }} de {{ personas.length }} registrados</strong>
    </v-chip>
  </div>

  <!-- Panel de resultado -->
  <div class="pa-4" style="min-height: 200px;">
    <!-- Estado vacío -->
    <div v-if="!personaEncontrada && !personaYaRegistrada && !rutNoEncontrado" class="d-flex flex-column align-center justify-center"
      style="min-height: 160px;">
      <v-icon size="48" color="grey-lighten-1">mdi-qrcode-scan</v-icon>
      <p class="text-grey-lighten-1 mt-2">Escanea un QR para comenzar</p>
    </div>

    <!-- Ya registrada -->
    <v-alert v-else-if="personaYaRegistrada" type="warning" variant="tonal" prominent>
      <div class="font-weight-bold">Ya registrada</div>
      <div><strong>{{ personaYaRegistrada.nombre }}</strong> ({{ personaYaRegistrada.rut }}) ya tiene ingreso.</div>
      <template #append>
        <v-btn variant="text" icon="mdi-close" @click="personaYaRegistrada = null" />
      </template>
    </v-alert>

    <!-- Persona encontrada -->
    <div v-else-if="personaEncontrada">

      <v-card color="success" variant="tonal" class="py-2">
        <v-list-item>
          <template v-slot:prepend>
            <v-avatar color="success">
              <v-icon color="white">mdi-check</v-icon>
            </v-avatar>
          </template>

          <v-list-item-title class="font-weight-bold text-title-large">
            {{ personaEncontrada.nombre }}
          </v-list-item-title>
          <v-list-item-subtitle class="text-title-medium">{{ personaEncontrada.rut }}</v-list-item-subtitle>
          <template v-slot:append>
            <v-btn variant="text" icon="mdi-close" @click="personaEncontrada = null" />
          </template>
        </v-list-item>
      </v-card>

      <v-container>
        <v-row>
          <v-col cols="6">
            <v-btn color="error" variant="elevated" size="x-large" :loading="loading" @click="registrar(false)" block>
              SIN KIT
            </v-btn>
          </v-col>
          <v-col cols="6">
            <v-btn color="primary" variant="elevated" size="x-large" :loading="loading" @click="registrar(true)" block>
              CON KIT
            </v-btn>
          </v-col>
        </v-row>
      </v-container>
    </div>

    <!-- No encontrado -->
    <v-alert v-else-if="rutNoEncontrado" type="error" variant="tonal" prominent>
      <div class="font-weight-bold">Persona no encontrada</div>
      <div>El RUT <strong>{{ rutNoEncontrado }}</strong> no existe en la lista.</div>
      <template #append>
        <v-btn variant="text" icon="mdi-close" @click="rutNoEncontrado = null" />
      </template>
    </v-alert>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { db } from '@/db.js'
import { useRegistro } from '@/composables/useRegistro.js'
import EscanerQR from '@/components/EscanerQR.vue'

const personas = ref([])
const registros = ref([])
const personaEncontrada = ref(null)
const personaYaRegistrada = ref(null)
const rutNoEncontrado = ref(null)

const { loading, registrar: _registrar } = useRegistro()

const ingresados = computed(() => {
  const rutsIngresados = new Set(registros.value.map((r) => r.rut))
  return personas.value.filter((p) => rutsIngresados.has(p.rut)).length
})

onMounted(async () => {
  personas.value = await db.personas.toArray()
  registros.value = await db.registros.toArray()
})

function onQrScanned(rawValue) {
  personaEncontrada.value = null
  personaYaRegistrada.value = null
  rutNoEncontrado.value = null
  let rut = null
  try {
    rut = new URL(rawValue).searchParams.get('RUN')
  } catch {
    rut = rawValue
  }
  const persona = personas.value.find((p) => p.rut === rut)
  if (!persona) {
    rutNoEncontrado.value = rut ?? rawValue
  } else if (registros.value.some((r) => r.rut === rut)) {
    personaYaRegistrada.value = persona
  } else {
    personaEncontrada.value = persona
  }
}

async function registrar(conKit) {
  await _registrar(personaEncontrada.value, conKit, 'scanner')
  registros.value = await db.registros.toArray()
  personaEncontrada.value = null
}
</script>
