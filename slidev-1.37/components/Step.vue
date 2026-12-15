<script setup lang="ts">
defineProps<{ n?: string | number }>()
</script>

<template>
  <div class="step">
    <span class="step__n">{{ n }}</span>
    <span><slot /></span>
  </div>
</template>
