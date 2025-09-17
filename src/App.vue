<template>
  <div class="w-full min-h-screen flex items-center justify-center bg-gray-50">
    <div class="w-full max-w-md p-6 bg-white rounded-lg shadow-lg">
      <div class="text-2xl font-semibold text-center text-gray-800 mb-6">
        Random Cat Fact
      </div>

      <button
        @click="fetchCatFact"
        class="w-full py-3 bg-indigo-500 text-white rounded-md hover:bg-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-400 focus:ring-opacity-50 mb-4"
      >
        Get Cat Fact
      </button>

      <div v-if="fact" class="bg-gray-100 p-4 rounded-md text-gray-700">
        <p>{{ fact }}</p>
      </div>

      <div v-if="loading" class="text-center text-gray-600">
        <p>Loading...</p>
      </div>

      <div v-if="error" class="text-center text-red-600">
        <p>Oops! Something went wrong. Please try again later.</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const fact = ref(null);
const loading = ref(false);
const error = ref(false);
const apiUrl = import.meta.env.VITE_MEOW_API_URL;

const fetchCatFact = async () => {
  loading.value = true;
  error.value = false;
  fact.value = null;

  try {
    const response = await fetch(apiUrl);
    const data = await response.json();
    fact.value = data.data[0];
  } catch (err) {
    error.value = true;
  } finally {
    loading.value = false;
  }
};
</script>
