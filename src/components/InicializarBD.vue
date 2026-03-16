<template>
  <v-alert v-if="mensaje" :type="tipoAlerta" class="mb-3" density="compact" variant="tonal">
    {{ mensaje }}
  </v-alert>

  <v-btn :loading="estado === 'cargando'" color="primary" :disabled="estado === 'cargando' || estado === 'exito'"
    @click="inicializar" block size="large">
    Cargar Lista de Personas
  </v-btn>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import { db } from "@/db.js";
import personasEjemplo from "@/data/personas-ejemplo.json";

const estado = ref("idle"); // idle | cargando | exito | error
const mensaje = ref("");


const tipoAlerta = computed(() => {
  return estado.value === "exito" ? "success" : "error";
});

onMounted(async () => {
  const count = await db.personas.count();
  if (count > 0) {
    estado.value = "exito";
    mensaje.value = `${count} personas cargadas`;
  }
});

async function inicializar() {
  if (!confirm("¿Cargar personas de ejemplo en la base de datos?")) return;
  estado.value = "cargando";
  mensaje.value = "";
  try {
    await db.personas.bulkPut(personasEjemplo);
    estado.value = "exito";
    mensaje.value = `${personasEjemplo.length} personas cargadas`;
  } catch (e) {
    estado.value = "error";
    mensaje.value = `Error: ${e.message}`;
  }
}
</script>
