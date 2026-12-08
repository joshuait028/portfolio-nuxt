<script setup lang="ts">
definePageMeta({
  hideNavbar: true,
  hideFooter: true
})

useHead({
  title: 'Joshua Roy Arrogante | Web Portfolio'
})

useSeoMeta({
  description: 'Portfolio of Joshua Roy Arrogante, an aspiring web developer.',
  ogTitle: 'Joshua Roy Arrogante | Web Portfolio',
  ogDescription: 'Portfolio of Joshua Roy Arrogante, an aspiring web developer.',
  ogType: 'website',
  twitterCard: 'summary'
})
</script>

<template>
  <main class="home-section">
    <div class="profile-container">
      <img
        src="/images/arrogante-website-profile.webp"
        alt="Joshua Roy Arrogante"
        class="profile-image"
      >
    </div>

    <h1 class="home-title">
      Joshua Roy Arrogante
    </h1>

    <p class="home-text">
      An Aspiring Web Developer.
    </p>

    <div class="home-buttons">
      <NuxtLink to="/about-me.html" class="home-button">
        <PageIcon class="home-button-icon" name="about" />
        About
      </NuxtLink>
      <NuxtLink to="/work-experience.html" class="home-button">
        <PageIcon class="home-button-icon" name="work" />
        Experience
      </NuxtLink>
      <NuxtLink to="/tech-stack.html" class="home-button">
        <PageIcon class="home-button-icon" name="tech" />
        Tech Stack
      </NuxtLink>
      <NuxtLink to="/certifications.html" class="home-button">
        <PageIcon class="home-button-icon" name="certifications" />
        Certifications
      </NuxtLink>
      <NuxtLink to="/contact-me.html" class="home-button">
        <PageIcon class="home-button-icon" name="contact" />
        Contact
      </NuxtLink>
    </div>
  </main>
</template>
