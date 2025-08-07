<script setup>
// used while directly calling the file import jobsData from '@/jobs.json'
import { defineProps,ref,computed,onMounted,reactive } from 'vue'
import JobListing from './jobListing.vue'
import axios from 'axios';
import { RouterLink } from 'vue-router';
import PulseLoader from 'vue-spinner/src/PulseLoader.vue';
const props=defineProps({
    limit: Number,
    showButton:
    {
        type: Boolean,
        default: false
    }
});
//const jobs = jobsData
//const jobs = ref([]);
const state = reactive({
  jobs: [],
  isLoading: true
});
onMounted(async()=>
{
  try {
    const response = await axios.get('/api/jobs');; // Replace with your API endpoint
    state.jobs = response.data;
  } catch (error) {
    console.error('Error fetching jobs:',error);

  }
  finally {
    state.isLoading = false;
  }
})
</script>

<template>
    <section class="bg-green-50 px-4 py-10">
        <h2 class="text-3xl font-bold  md:grid-cols-3 text-green-500 mb-6 text-center">
                Browse Jobs
            </h2>
            <!-- Show Loading Spinner While Loading is True-->
            <div v-if="state.isLoading" class="text-center text-gray-600 py-10">
                <PulseLoader color="#4A5568" />
            </div>


            <!-- Show Jobs if Loading is done -->
            <div v-else class="text-center"></div>
                <div class="container-xl lg:container m-auto">
                    <div class="grid md:grid-cols-3 gap-6">
                        <JobListing v-for="job in state.jobs.slice(0, limit || state.jobs.length)" :key="job.id" :job="job" />
                    </div>
                </div>
    </section>
    <section v-if="showButton" class="m-auto max-w-lg my-10 px-6">
  <RouterLink
    to="/jobs"
    class="block bg-black text-white text-center py-4 px-6 rounded-xl hover:bg-gray-700"
  >
    View All Jobs
  </RouterLink>
</section>
</template>
