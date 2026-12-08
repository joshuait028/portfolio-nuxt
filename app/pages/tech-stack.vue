<script setup lang="ts">
definePageMeta({
  alias: '/tech-stack.html'
})

useHead({
  title: 'Joshua Roy Arrogante | Tech Stack'
})

useSeoMeta({
  description: 'Explore the technologies Joshua Roy Arrogante is currently learning and working with, including HTML, CSS, JavaScript, Vue.js, Nuxt, Java, SQL, Git, GitHub, and VS Code.',
  ogTitle: 'Joshua Roy Arrogante | Tech Stack',
  ogDescription: 'Explore the technologies Joshua Roy Arrogante is currently learning and working with, including HTML, CSS, JavaScript, Vue.js, Nuxt, Java, SQL, Git, GitHub, and VS Code.',
  ogType: 'website',
  twitterCard: 'summary'
})

const technologies = [
  { name: 'HTML', image: '/images/html-logo.png', alt: 'HTML Logo' },
  { name: 'CSS', image: '/images/css-logo.png', alt: 'CSS Logo' },
  { name: 'JavaScript', image: '/images/javascript-logo.webp', alt: 'JavaScript Logo' },
  { name: 'Vue.js', image: '/images/vue-logo.webp', alt: 'Vue.js Logo' },
  { name: 'Nuxt', image: '/images/nuxt-logo.webp', alt: 'Nuxt Logo' },
  { name: 'Java', image: '/images/java-logo.webp', alt: 'Java Logo' },
  { name: 'SQL', image: '/images/mysql-logo.webp', alt: 'MySQL Logo' },
  { name: 'Git', image: '/images/git-logo.webp', alt: 'Git Logo' },
  { name: 'GitHub', image: '/images/github-logo.webp', alt: 'GitHub Logo' },
  { name: 'VS Code', image: '/images/visual-studio-code-logo.webp', alt: 'VS Code Logo' }
]
</script>

<template>
  <main class="tech">
    <p class="tech-label">TECH STACK</p>

    <h1>Tech-Stack</h1>

    <p class="tech-text">
      I use different programming languages and tools to build websites,
      systems, and practice software development. These are the technologies
      I am currently learning and working with.
    </p>

    <div class="tech-grid">
      <TechStackCard
        v-for="technology in technologies"
        :key="technology.name"
        :name="technology.name"
        :image="technology.image"
        :alt="technology.alt"
      />
    </div>
  </main>
</template>
