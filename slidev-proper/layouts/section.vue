<script setup lang="ts">
defineProps<{ num?: string; heading?: string; small?: boolean }>()
</script>

<template>
  <div class="canvas section">
    <div class="section__ghost">{{ num }}</div>
    <div class="section__inner">
      <div class="eyebrow">Section</div>
      <div class="section__title" :class="{ 'section__title--sm': small }" v-html="heading" />
      <div class="tri"><span /><span /><span /></div>
    </div>
  </div>
</template>
