<template>
  <div class="pa-3">
    <v-text-field v-model="busqueda" placeholder="Buscar por nombre o RUT..." prepend-inner-icon="mdi-magnify" clearable
      hide-details density="compact" variant="outlined" flat />
  </div>
  <v-divider />
  <v-data-table :headers="headers" :items="itemsFormateados" :items-per-page="1000" hide-default-footer
    :search="busqueda" hide-default-header>
    <template v-slot:[`item.nombre`]="{ item }">
      <v-list-item :title="item.nombre" :subtitle="item.rut" lines="two" class="px-0">
        <template v-slot:append>
          <v-list-item-action class="flex-column align-end">
            <small class="text-high-emphasis">{{ item.timestampFormateado }}</small>
            <small class="text-high-emphasis opacity-60 text-uppercase">KIT: {{ item.kitFormateado }}</small>
          </v-list-item-action>
        </template>
      </v-list-item>
    </template>
  </v-data-table>
  <v-divider />
</template>

<script setup>
import { computed, ref } from 'vue'

const busqueda = ref('')

const props = defineProps({
  items: {
    type: Array,
    required: true,
  },
})

const headers = [{ title: 'Nombre', key: 'nombre' }]

const itemsFormateados = computed(() =>
  props.items.map((item) => ({
    ...item,
    timestampFormateado: item.timestamp
      ? new Date(item.timestamp).toLocaleTimeString('es-CL', { hour: '2-digit', minute: '2-digit' })
      : '',
    kitFormateado: item.kit ? 'sí' : 'no',
  }))
)
</script>
