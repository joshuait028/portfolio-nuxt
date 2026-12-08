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
  current?: boolean
  logo?: string
  description?: string
  skills?: string[]
}

// Newest first.
const experiences: Experience[] = [
  {
    role: 'Agent',
    company: 'TaskUs',
    dates: 'August 2026 – Present',
    current: true,
    logo: '/images/taskus-logo.webp',
    description: 'Part of a customer support team focused on delivering fast, helpful, and friendly service to customers of the organization\'s global clients.',
    skills: [
      'Customer Service',
      'Communication',
      'Active Listening',
      'Problem Solving',
      'Empathy',
      'Time Management',
      'Multitasking',
      'Attention to Detail'
    ]
  }
]
</script>

<template>
  <main class="about-wrapper">
    <section class="intro-section">
      <p class="about-label">EXPERIENCE</p>

      <h1 class="main-title">Work Experience</h1>

      <p class="intro-text">
        The roles where I have put my skills into practice, worked with
        people, and kept growing along the way.
      </p>
    </section>

    <ul
      v-if="experiences.length"
      class="d-timeline d-timeline-vertical d-timeline-compact d-timeline-snap-icon experience-timeline"
    >
      <li
        v-for="(experience, index) in experiences"
        :key="`${experience.company}-${experience.dates}`"
      >
        <hr v-if="index > 0">

        <div class="d-timeline-middle">
          <span
            class="experience-marker"
            :class="{ 'is-current': experience.current }"
            aria-hidden="true"
          ></span>
        </div>

        <div class="d-timeline-end about-card experience-card">
          <div v-if="experience.logo" class="experience-logo">
            <img :src="experience.logo" :alt="`${experience.company} logo`">
          </div>

          <div class="experience-body">
            <header class="experience-header">
              <div>
                <h2>{{ experience.role }}</h2>
                <p class="experience-company">
                  {{ experience.company }}
                  <span v-if="experience.current" class="experience-current">
                    <span class="experience-current-dot" aria-hidden="true"></span>
                    Current
                  </span>
                </p>
              </div>
              <p class="experience-dates">
                <PageIcon class="experience-dates-icon" name="calendar" />
                {{ experience.dates }}
              </p>
            </header>

            <p v-if="experience.description" class="experience-description">
              {{ experience.description }}
            </p>

            <div v-if="experience.skills?.length" class="experience-skills">
              <span class="mini-label">SKILLS</span>
              <ul class="experience-skill-list">
                <li v-for="skill in experience.skills" :key="skill">
                  {{ skill }}
                </li>
              </ul>
            </div>
          </div>
        </div>

        <hr>
      </li>
    </ul>

    <p v-else class="experience-empty">
      Work experience details are coming soon.
    </p>
  </main>
</template>
