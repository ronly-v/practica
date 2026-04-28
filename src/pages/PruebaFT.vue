<template>
  <q-page class="q-pa-lg">
    <div class="text-h4 q-mb-xl text-center">Registrar en la Tabla</div>
    <div class="row q-col-gutter-lg">     
      <div class="col-12 col-md-5">
        <FormularioUsuario @nuevoUsuario="agregarALista" />
      </div>
      <div class="col-12 col-md-7">
        <TablaUsuario :filas="listaUsuarios" />
      </div>
    </div>
  </q-page>
</template>

<script setup lang="ts">
  import { ref } from 'vue';
  import type { Usuario } from 'components/models';
  import FormularioUsuario from 'components/FormularioUsuario.vue';
  import TablaUsuario from 'components/TablaUsuario.vue';

  const listaUsuarios = ref<Usuario[]>([]);
  const agregarALista = (usuario: Usuario) => {
    listaUsuarios.value.push(usuario);
  };
</script>