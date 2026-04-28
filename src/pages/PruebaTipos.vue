<template>
  <q-page class="q-pa-md">
    <div class="text-h5 q-mb-md">Mi Cuaderno de Pruebas</div>
    
    <div class="row q-col-gutter-md">
      <q-card class="col-12 col-md-6">
        <q-card-section class="bg-blue text-white">Lógica Vue (Reactiva)</q-card-section>
        <q-card-section>
          <div class="text-h2 text-center">{{ contador }}</div>
        </q-card-section>
        <q-card-actions align="center">
          <q-btn color="blue" label="Sumar +1" @click="incrementar" />
        </q-card-actions>
      </q-card>

      <q-card class="col-12 col-md-6">
        <q-card-section class="bg-teal text-white">Lógica TypeScript</q-card-section>
        <q-card-section>
          <q-input v-model="mensaje" label="Escribe algo" />
          <p class="q-mt-sm">Longitud del texto: <strong>{{ longitud }}</strong></p>
        </q-card-section>
      </q-card>
    </div>
  </q-page>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

// --- AQUÍ ESTÁ EL TYPESCRIPT ---

// 1. Definimos un tipo de dato numérico (como en C#)
const contador = ref<number>(0);

function incrementar(): void {
  contador.value++; // .value es necesario en el script para acceder al dato de un ref
}

// 2. Definimos un tipo string
const mensaje = ref<string>('');

// 3. Una propiedad computada (se actualiza sola)
// Especificamos que el resultado SIEMPRE será un número (number)
const longitud = computed((): number => {
  return mensaje.value.length;
});
</script>