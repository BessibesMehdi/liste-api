<script setup>
import { ref } from 'vue';
const libelle = ref(''); // c’est une variable réactive
const emit = defineEmits(['eventAdd']); // définir l'événement eventAdd
</script>
<template>
  <form @submit.prevent="$emit('eventAdd', libelle)">
    <input v-model="libelle" type="text" placeholder="Nouvelle tâche" />
    <button type="submit">Ajouter</button>
  </form>
</template>
