<template>
  <q-page class="row items-center justify-evenly">
    <example-component
      title="Example component"
      active
      :todos="todos"
      :meta="meta"
    ></example-component>

<q-separator spaced />

    <div class="q-gutter-sm q-mb-lg">
      <q-btn label="Alerta Simple" color="primary" @click="alert = true" />
      <q-btn label="Confirmar" color="secondary" @click="confirm = true" />
      <q-btn label="Prompt" color="accent" @click="prompt = true" />
    </div>

    <q-dialog v-model="alert">
      <q-card>
        <q-card-section class="text-h6">Aviso Original</q-card-section>
        <q-card-section>Este es el mensaje de la página principal.</q-card-section>
        <q-card-actions align="right">
          <q-btn flat label="Cerrar" color="primary" v-close-popup />
        </q-card-actions>
      </q-card>
    </q-dialog>

    <q-dialog v-model="confirm" persistent>
      <q-card>
        <q-card-section class="row items-center">
          <q-avatar icon="signal_wifi_off" color="negative" text-color="white" />
          <span class="q-ml-sm">¿Deseas desconectar la red?</span>
        </q-card-section>

        <q-card-actions align="right">
          <q-btn flat label="Cancelar" color="primary" v-close-popup />
          <q-btn flat label="Aceptar" color="negative" v-close-popup />
        </q-card-actions>
      </q-card>
    </q-dialog>

    <q-dialog v-model="prompt" persistent>
      <q-card style="min-width: 350px">
        <q-card-section>
          <div class="text-h6">Tu dirección</div>
        </q-card-section>

        <q-card-section class="q-pt-none">
          <q-input
            dense
            v-model="address"
            autofocus
            @keyup.enter="prompt = false"
            placeholder="Escribe aquí..."
          />
        </q-card-section>

        <q-card-actions align="right" class="text-primary">
          <q-btn flat label="Cerrar" v-close-popup />
          <q-btn flat label="Guardar" v-close-popup @click="guardarDireccion" />
        </q-card-actions>
      </q-card>
    </q-dialog>

    <div class="q-pa-md bg-grey-2 rounded-borders">
      <p class="text-caption">Este botón es un componente hijo:</p>
      <BotonAviso
        etiqueta="Alerta desde Hijo" 
        color="purple"
        @hacerClick="alertComponente = true"
      />
    </div>

    <q-dialog v-model="alertComponente">
      <q-card>
        <q-card-section class="text-h6 bg-purple text-white">¡Éxito!</q-card-section>
        <q-card-section class="q-mt-md">
          Hiciste click en el componente hijo y el padre abrió este aviso específico.
        </q-card-section>
        <q-card-actions align="right">
          <q-btn flat label="Entendido" color="purple" v-close-popup />
        </q-card-actions>
      </q-card>
    </q-dialog>

  </q-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import type { Todo, Meta } from 'components/models';
import ExampleComponent from 'components/ExampleComponent.vue';
import BotonAviso from 'components/BotonAviso.vue';

const alert = ref(false);
const alertComponente  = ref(false);
const confirm = ref(false);
const prompt = ref(false);
const address = ref('');

const todos = ref<Todo[]>([
  {
    id: 1,
    content: 'Aprender Props',
  },
  {
    id: 2,
    content: 'Aprender Emits',
  },
  {
    id: 3,
    content: 'ct3',
  },
  {
    id: 4,
    content: 'ct4',
  },
  {
    id: 5,
    content: 'ct565',
  },
]);

const meta = ref<Meta>({
  totalCount: 1200,
});


// Función de ejemplo para el prompt
const guardarDireccion = () =>
{
  console.log('Dirección guardada:', address.value);
};
</script>