<!-- src/views/HomeView.vue -->
<script setup>
import Hero from '@/components/Hero.vue'
import HomeCards from '@/components/HomeCards.vue'
import JobLists from '@/components/jobLists.vue' // ✅ Fixed casing
</script>

<template>
  <Hero title="Jobs AnyWhere" subtitle="Find your dream job" />
  <HomeCards />
  <JobLists :limit="3" :showButton="true" />
</template>
