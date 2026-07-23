<script setup lang="ts">
defineProps<{ num?: string }>()
</script>

<template>
  <div class="agenda__row">
    <span class="agenda__num">{{ num }}</span>
    <span class="agenda__label"><slot /></span>
  </div>
</template>
