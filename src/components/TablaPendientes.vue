<template>
  <v-container>
    <v-card border flat>
      <div class="pa-4">
        <v-text-field v-model="busqueda" placeholder="Buscar por nombre o RUT..." prepend-inner-icon="mdi-magnify"
          clearable hide-details density="compact" variant="outlined" flat autocomplete="off" />
      </div>
      <v-divider />
      <v-data-table :headers="headers" :items="items" :items-per-page="500" :search="busqueda"
        :hide-default-header="true" hide-default-footer style="cursor: pointer"
        @click:row="(_, { item }) => emit('select', item)">
        <template v-slot:[`item.nombre`]="{ item }">
          <v-list-item :title="item.nombre" :subtitle="item.rut" lines="two" class="px-0" />
        </template>
      </v-data-table>
    </v-card>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
  items: {
    type: Array,
    required: true,
  },
})

const busqueda = ref('')

const emit = defineEmits(['select'])

const headers = [{ title: 'Nombre', key: 'nombre' }]
</script>
