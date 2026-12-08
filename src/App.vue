<script setup>
import { ref, onMounted, watch } from 'vue'
import SearchInput from './Components/SearchInput.vue'
import WeatherCard from './Components/WeatherCard.vue'
import HourlyView from './Components/HourlyView.vue'
import ThreeDayForecastView from './Components/ThreeDayForecast.vue'

const currentView = ref('overview')

const savedPlaces = ref([])

const visiblePlaces = ref([])

onMounted(() => {
  const stored = localStorage.getItem('savedWeatherPlaces')
  if (stored) {
    savedPlaces.value = JSON.parse(stored)
    visiblePlaces.value = [...savedPlaces.value]
  }
})

watch(
  savedPlaces,
  (newPlaces) => {
    localStorage.setItem('savedWeatherPlaces', JSON.stringify(newPlaces))
  },
  { deep: true },
)

const isVisible = (name) => {
  return visiblePlaces.value.some((p) => p.location.name === name)
}

const addPlace = (data) => {
  const isSaved = savedPlaces.value.some((p) => p.location.name === data.location.name)

  if (!isSaved) {
    savedPlaces.value.push(data)
  }

  if (!isVisible(data.location.name)) {
    visiblePlaces.value.push(data)
  }
}

const togglePlaceView = (place) => {
  if (isVisible(place.location.name)) {
    visiblePlaces.value = visiblePlaces.value.filter((p) => p.location.name !== place.location.name)
  } else {
    visiblePlaces.value.push(place)
  }
}

const deletePlace = (name) => {
  savedPlaces.value = savedPlaces.value.filter((p) => p.location.name !== name)
  visiblePlaces.value = visiblePlaces.value.filter((p) => p.location.name !== name)
}
</script>

<template>
  <main class="max-w-5xl mx-auto p-4">
    <!-- Date -->
    <div class="text-center mb-4">
      {{
        new Date().toLocaleDateString('en-us', {
          weekday: 'long',
          year: 'numeric',
          month: 'long',
          day: 'numeric',
        })
      }}
    </div>

    <!-- Navigation links -->
    <nav class="flex justify-center gap-6 border-b border-gray-200 pb-3 mb-6">
      <a
        href="#overview"
        @click.prevent="currentView = 'overview'"
        class="font-medium pb-1 transition"
      >
        Current Weather
      </a>
      <a href="#hourly" @click.prevent="currentView = 'hourly'" class="font-medium pb-1 transition">
        Hourly
      </a>
      <a
        href="#3-day-forecast"
        @click.prevent="currentView = 'threeDay'"
        class="font-medium pb-1 transition"
      >
        3 Day Forecast
      </a>
    </nav>

    <!-- Search -->
    <div class="mb-6">
      <SearchInput @place-data="addPlace" />
    </div>

    <!-- Saved Locations Bar -->
    <div v-if="savedPlaces.length > 0" class="mb-6">
      <h2 class="text-sm font-semibold uppercase tracking-wider text-gray-500 mb-2">
        Saved Locations
      </h2>
      <div class="flex flex-wrap gap-2">
        <div
          v-for="place in savedPlaces"
          :key="place.location.name"
          class="flex items-center rounded-lg border px-3 py-1.5 text-sm transition"
          :class="
            isVisible(place.location.name)
              ? 'bg-blue-600 text-white border-blac-600'
              : 'bg-white text-gray-800 border-gray-300 hover:bg-gray-100'
          "
        >
          <button
            type="button"
            @click="togglePlaceView(place)"
            class="font-medium pr-2 cursor-pointer"
          >
            {{ place.location.name }}
          </button>

          <button
            type="button"
            @click.stop="deletePlace(place.location.name)"
            aria-label="Remove location"
            class="ml-1 text-xs opacity-75 hover:opacity-100 font-bold cursor-pointer"
          >
            X
          </button>
        </div>
      </div>
    </div>

    <div v-if="visiblePlaces.length > 0">
      <!-- weather card -->
      <div v-if="currentView === 'overview'" class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div v-for="place in visiblePlaces" :key="place.location.name">
          <WeatherCard :place="place" @delete-place="deletePlace" />
        </div>
      </div>

      <HourlyView v-else-if="currentView === 'hourly'" :places="visiblePlaces" />
      <ThreeDayForecastView v-else-if="currentView === 'threeDay'" :places="visiblePlaces" />
    </div>
  </main>
</template>
