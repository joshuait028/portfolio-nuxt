<script setup lang="ts">
const route = useRoute()
const showNavbar = computed(() => !route.meta.hideNavbar)
const showFooter = computed(() => !route.meta.hideFooter)

useHead({
  bodyAttrs: {
    class: computed(() => (showNavbar.value ? '' : 'no-navbar'))
  }
})
</script>

<template>
  <div class="site-layout">
    <SiteNavbar v-if="showNavbar" />
    <div class="site-content">
      <slot />
    </div>
    <SiteFooter v-if="showFooter" />
  </div>
</template>
