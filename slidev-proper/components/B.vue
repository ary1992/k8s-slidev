<script setup lang="ts">
defineProps<{ mark?: string; sm?: boolean }>()
</script>

<template>
  <div class="bullet" :class="{ 'bullet--sm': sm }">
    <span
      class="bullet__mark"
      :class="{ 'bullet__mark--warn': mark === 'warn' || mark === '!',
                'bullet__mark--del': mark === 'del' }"
    >{{ mark === 'del' || mark === 'warn' ? '▸' : (mark === '!' ? '!' : '▸') }}</span>
    <span><slot /></span>
  </div>
</template>
