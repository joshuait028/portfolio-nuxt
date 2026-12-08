<script setup lang="ts">
const route = useRoute()
const isMenuOpen = ref(false)

import type { PageIconName } from './PageIcon.vue'

const navigationItems: { label: string, to: string, icon: PageIconName }[] = [
  { label: 'Home', to: '/', icon: 'home' },
  { label: 'About', to: '/about-me.html', icon: 'about' },
  { label: 'Tech Stack', to: '/tech-stack.html', icon: 'tech' },
  { label: 'Certifications', to: '/certifications.html', icon: 'certifications' },
  { label: 'Contact', to: '/contact-me.html', icon: 'contact' }
]

function isActive(to: string) {
  return route.path === to
}

function closeMenu() {
  isMenuOpen.value = false
}

watch(() => route.path, closeMenu)
</script>

<template>
  <nav class="navbar bg-base-100 shadow-sm" role="navigation" aria-label="main navigation">
    <div class="flex-1 navbar-brand">
      <NuxtLink class="navbar-item" to="/" aria-label="Joshua Arrogante home">
        <img
          src="/images/arrogante-website-logo-white.svg"
          alt="Logo"
        >
      </NuxtLink>
    </div>

    <button
      class="navbar-burger"
      :class="{ 'is-active': isMenuOpen }"
      type="button"
      :aria-expanded="isMenuOpen"
      aria-controls="navbarMenu"
      :aria-label="isMenuOpen ? 'Close navigation menu' : 'Open navigation menu'"
      @click="isMenuOpen = !isMenuOpen"
    >
      <span aria-hidden="true"></span>
      <span aria-hidden="true"></span>
      <span aria-hidden="true"></span>
      <span aria-hidden="true"></span>
    </button>

    <div
      class="flex-none navbar-menu"
      id="navbarMenu"
      :class="{ 'is-active': isMenuOpen }"
    >
      <ul class="menu menu-horizontal">
        <li v-for="item in navigationItems" :key="item.to">
          <NuxtLink
            :class="[
              item.to === '/contact-me.html'
                ? 'button is-primary navbar-item'
                : 'navbar-item',
              { 'is-active': isActive(item.to) }
            ]"
            :to="item.to"
            :aria-current="isActive(item.to) ? 'page' : undefined"
            @click="closeMenu"
          >
            <PageIcon class="nav-icon" :name="item.icon" />
            {{ item.label }}
          </NuxtLink>
        </li>
      </ul>
    </div>
  </nav>
</template>
