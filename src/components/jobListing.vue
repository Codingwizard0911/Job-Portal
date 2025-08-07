<script setup>
import { defineProps,computed,ref } from 'vue'
import { RouterLink } from 'vue-router';

const props = defineProps({
  job: {
    type: Object,
  }
});
const showFullDesc = ref(false);
const toggleFullDesc = () => {
  showFullDesc.value = !showFullDesc.value;
}

const truncatedDesc = computed(() => {
    let desc = props.job.description;
    if (!showFullDesc.value) {
        desc = desc.slice(0, 50) + '...';
    }
    return desc;
});
</script>

<template>
  <section class="bg-green-50 px-4 py-6 md:py-10 rounded-lg shadow-md">
    <div class="max-w-4xl mx-auto">
      <div class="bg-white rounded-xl shadow p-6 md:p-8">
        <!-- Job Type -->
        <div class="text-gray-600 mb-2">{{ job.type }}</div>

        <!-- Job Title -->
        <h3 class="text-2xl font-bold text-gray-800 mb-4">{{ job.title }}</h3>

        <!-- Description -->
        <div class="text-gray-700 mb-4">
          {{ truncatedDesc }}
          <button class="ml-2 text-blue-600 hover:underline text-sm" @click="toggleFullDesc">
            {{ showFullDesc ? 'Show Less' : 'Show More' }}
          </button>
        </div>

        <!-- Salary -->
        <div class="text-green-600 font-semibold text-lg mb-4">
          {{ job.salary }}
        </div>

        <!-- Divider -->
        <div class="border-t border-gray-200 my-4"></div>

        <!-- Footer Info -->
        <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3">
          <div class="text-orange-700 flex items-center">
            <i class="pi pi-map-marker mr-1"></i>
            {{ job.location }}
          </div>

          <RouterLink
            :to="'/jobs/' + job.id"
            class="bg-green-500 hover:bg-green-600 text-white px-5 py-2 rounded-lg text-sm text-center transition"
          >
            Read More
          </RouterLink>
        </div>
      </div>
    </div>
  </section>
</template>
