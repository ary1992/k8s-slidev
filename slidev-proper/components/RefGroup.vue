<script setup lang="ts">
defineProps<{ title?: string }>()
</script>

<template>
  <div>
    <div class="refs__group-title">{{ title }}</div>
    <div class="refs__links">
      <slot />
    </div>
  </div>
</template>
