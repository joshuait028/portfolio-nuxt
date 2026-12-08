<script setup lang="ts">
definePageMeta({
  alias: '/work-experience.html'
})

useHead({
  title: 'Joshua Roy Arrogante | Work Experience'
})

useSeoMeta({
  description: 'Work experience of Joshua Roy Arrogante, a BSIT student at St. Dominic College of Asia.',
  ogTitle: 'Joshua Roy Arrogante | Work Experience',
  ogDescription: 'Work experience of Joshua Roy Arrogante, a BSIT student at St. Dominic College of Asia.',
  ogType: 'website',
  twitterCard: 'summary'
})

interface Experience {
  role: string
  company: string
  dates: string
  description: string
}

// Newest first. Example entry:
// { role: 'IT Intern', company: 'Company Name', dates: 'June 2025 – August 2025', description: 'What you did.' }
const experiences: Experience[] = []
</script>

<template>
  <main class="about-wrapper">
    <section class="intro-section">
      <p class="about-label">EXPERIENCE</p>

      <h1 class="main-title">Work Experience</h1>

      <p class="intro-text">
        The roles and hands-on work where I have applied and grown my
        skills in technology.
      </p>
    </section>

    <section v-if="experiences.length" class="about-grid">
      <div
        v-for="experience in experiences"
        :key="`${experience.company}-${experience.dates}`"
        class="about-card wide-card"
      >
        <span class="mini-label">{{ experience.dates }}</span>
        <h2>{{ experience.role }}</h2>
        <p class="experience-company">{{ experience.company }}</p>
        <p>{{ experience.description }}</p>
      </div>
    </section>

    <p v-else class="experience-empty">
      Work experience details are coming soon.
    </p>
  </main>
</template>
