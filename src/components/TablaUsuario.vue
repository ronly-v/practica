<template>
  <div class="q-pa-md">
    <q-table
      title="Usuarios Registrados"
      :rows="filas"
      :columns="columnas"
      row-key="nombre"
      flat
      bordered
      no-data-label="No hay usuarios para mostrar"
    />
  </div>
</template>

<script setup lang="ts">

import type { Usuario } from './models';
import type { QTableProps } from 'quasar';

defineProps<{
  filas: Usuario[]
}>();

const columnas: QTableProps['columns'] = [
  {
    name: 'nombre',
    required: true,
    label: 'Nombre del Usuario',
    align: 'left',
    field: 'nombre',
    sortable: true
  },
  { 
    name: 'edad', 
    align: 'center', 
    label: 'Edad (años)', 
    field: 'edad', 
    sortable: true 
  }
];
</script>