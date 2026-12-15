<script setup lang="ts">
defineProps<{ head?: string; kind?: string }>()
const kindClass: Record<string, string> = {
  green: 'subhead--green', blue: 'subhead--blue',
  amber: 'subhead--amber', red: 'subhead--red',
}
</script>

<template>
  <div class="feature__col">
    <div v-if="head" class="subhead" :class="kindClass[kind || 'green']" v-html="head" />
    <slot />
  </div>
</template>
