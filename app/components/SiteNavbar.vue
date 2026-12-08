<script setup lang="ts">
const route = useRoute()
const isMenuOpen = ref(false)

// Icon paths are drawn on a 24x24 grid as 2px strokes.
const navigationItems = [
  {
    label: 'Home',
    to: '/',
    icon: ['M3 10.5 12 3l9 7.5', 'M5 9.5V21h14V9.5', 'M10 21v-6h4v6']
  },
  {
    label: 'About',
    to: '/about-me.html',
    icon: ['M12 12a4 4 0 1 0 0-8 4 4 0 0 0 0 8Z', 'M4 21a8 8 0 0 1 16 0']
  },
  {
    label: 'Tech Stack',
    to: '/tech-stack.html',
    icon: ['m8 7-5 5 5 5', 'm16 7 5 5-5 5', 'm14 4-4 16']
  },
  {
    label: 'Certifications',
    to: '/certifications.html',
    icon: ['M12 15a6 6 0 1 0 0-12 6 6 0 0 0 0 12Z', 'M8.5 14 7 22l5-3 5 3-1.5-8']
  },
  {
    label: 'Contact Me',
    to: '/contact-me.html',
    icon: ['M3 5h18v14H3z', 'm3 6 9 7 9-7']
  }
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
          src="/images/arrogante-website-logo.svg"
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
            <svg
              class="nav-icon"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <path v-for="d in item.icon" :key="d" :d="d" />
            </svg>
            {{ item.label }}
          </NuxtLink>
        </li>
      </ul>
    </div>
  </nav>
</template>
