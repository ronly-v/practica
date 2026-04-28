<template>
  <div class="q-pa-md">
    <q-card flat bordered style="max-width: 400px">
      <q-card-section>
        <div class="text-h6">Registro de Usuario</div>
      </q-card-section>

      <q-card-section>
        <q-form @submit="enviarFormulario" class="q-gutter-md">
          <q-input
            filled
            v-model="nombre"
            label="Nombre completo"
            hint="Ej: Juan Pérez"
            lazy-rules
            :rules="[val => (val && val.length > 0) || 'El nombre es obligatorio']"
          />

          <q-input
            filled
            type="number"
            v-model.number="edad"
            label="Edad"
            lazy-rules
            :rules="[
              val => (val !== null && val !== '') || 'La edad es obligatoria',
              val => (val > 0 && val < 110) || 'Ingresa una edad válida'
            ]"
          />

          <div class="row justify-end">
            <q-btn label="Agregar a Tabla" type="submit" color="primary" icon="person_add" />
          </div>
        </q-form>
      </q-card-section>
    </q-card>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

import type { Usuario } from './models';

const emit = defineEmits<{
  (e: 'nuevoUsuario', usuario: Usuario): void
}>();

const nombre = ref<string>('');
const edad = ref<number | null>(null);

const enviarFormulario = () => {
  if (nombre.value && edad.value !== null) {
    emit('nuevoUsuario', {
      nombre: nombre.value,
      edad: edad.value
    });

    nombre.value = '';
    edad.value = null;
  }
};
</script>