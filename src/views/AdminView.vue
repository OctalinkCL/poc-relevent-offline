<template>
  <v-container>
    <h1 class="text-headline-small font-weight-bold">Admin</h1>

    <section>
      <h3 class="text-title-medium font-weight-semibold">Control de Base de Datos Inicial</h3>
      <InicializarBD />
      <v-btn color="error" class="mt-3" @click="resetearBD" size="large" block>
        Eliminar TODOS los registros
      </v-btn>
    </section>

    <v-divider class="my-4" />

    <section>
      <h3 class="text-title-medium font-weight-semibold">Descargar datos</h3>
      <DescargarCSV />
    </section>

    <p class="text-caption text-grey text-center mt-6">v{{ VERSION }}</p>
  </v-container>
</template>

<script setup>
import { db } from "@/db.js";

const VERSION = '1.0.1'
import InicializarBD from "@/components/InicializarBD.vue";
import DescargarCSV from "@/components/DescargarCSV.vue";

async function resetearBD() {
  if (!confirm("¿Seguro que deseas borrar toda la base de datos? Esta acción no se puede deshacer.")) return;
  await db.registros.clear();
  await db.personas.clear();
  window.location.reload();
}
</script>
