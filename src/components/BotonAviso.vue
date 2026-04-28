<template>
  <q-btn 
    :label="etiqueta" 
    :color="color" 
    @click="avisarAlPadre" 
  />
</template>

<script setup lang="ts">
// 1. Definimos qué información RECIBE del padre (Props)
interface Props {
  etiqueta: string;
  color?: string;
}

withDefaults(defineProps<Props>(), {
  color: 'primary' // Color por defecto si el padre no manda uno
});

// 2. Definimos qué mensajes ENVÍA al padre (Emits)
const emit = defineEmits(['hacerClick']);

function avisarAlPadre() {
  // Aquí disparamos el evento
  emit('hacerClick');
}
</script>