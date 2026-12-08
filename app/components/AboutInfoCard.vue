<script setup lang="ts">
import type { PageIconName } from './PageIcon.vue'

withDefaults(defineProps<{
  label: string
  title: string
  icon?: PageIconName
  wide?: boolean
}>(), {
  icon: undefined,
  wide: false
})
</script>

<template>
  <div class="about-card" :class="{ 'wide-card': wide }">
    <span class="mini-label">{{ label }}</span>
    <h2>
      {{ title }}
      <PageIcon v-if="icon" class="about-card-icon" :name="icon" />
    </h2>
    <slot />
  </div>
</template>
