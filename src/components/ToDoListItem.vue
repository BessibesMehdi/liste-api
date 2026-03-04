<script setup>
defineProps(['chose']);
const emit = defineEmits(['eventDelete', 'eventFaire']);
</script>

<template>
  <li>
    {{ chose.toString() }}
    <button @click="$emit('eventDelete')">Delete</button>
    <button @click="$emit('eventFaire')">Faire</button>
  </li>
</template>

<style scoped></style>
