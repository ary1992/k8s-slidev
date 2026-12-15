<script setup lang="ts">
defineProps<{ kind?: string }>()
</script>

<template>
  <div class="callout" :class="kind === 'amber' ? 'callout--amber' : 'callout--green'">
    <slot />
  </div>
</template>
