<script setup lang="ts">
const props = defineProps<{
  heading?: string
  // right-side header pill — one of:
  kep?: string; kepUrl?: string          // green link pill
  api?: string                            // green text pill (API version)
  stage?: string; stageKind?: string      // colored stage pill (beta | alpha)
  // lead paragraph
  lead?: string
  // footer state line
  badge?: string; state?: string
  stateFull?: boolean                      // full-width footer bar (for two-col slides)
}>()

const badgeClass: Record<string, string> = {
  GA: 'state__badge--ga', Stable: 'state__badge--ga',
  Beta: 'state__badge--beta', Alpha: 'state__badge--alpha',
  Breaking: 'state__badge--break',
}
</script>

<template>
  <div class="canvas feature">
    <div class="feature__head">
      <div class="feature__title" v-html="heading" />
      <a v-if="kep" class="pill pill--kep" :href="kepUrl" target="_blank">{{ kep }}</a>
      <span v-else-if="api" class="pill pill--api">{{ api }}</span>
      <span
        v-else-if="stage"
        class="pill"
        :class="stageKind === 'alpha' ? 'pill--alpha' : 'pill--beta'"
      >{{ stage }}</span>
    </div>

    <div class="feature__body">
      <div class="feature__main">
        <p v-if="lead" class="feature__lead" v-html="lead" />
        <slot />
      </div>

      <div v-if="badge && !stateFull" class="state">
        <span class="state__badge" :class="badgeClass[badge]">{{ badge }}</span>
        <span v-html="state" />
      </div>
    </div>

    <div v-if="badge && stateFull" class="state state--full">
      <span class="state__badge" :class="badgeClass[badge]">{{ badge }}</span>
      <span v-html="state" />
    </div>
  </div>
</template>
