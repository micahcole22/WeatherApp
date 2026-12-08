<script setup>
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale,
} from 'chart.js'
import { Bar } from 'vue-chartjs'

ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)

defineProps({
  places: {
    type: Array,
    required: true,
  },
})

const getTempChartData = (place) => {
  const hours = place.forecast?.forecastday?.[0]?.hour || []

  return {
    labels: hours.map((h) => h.time.split(' ')[1]),
    datasets: [
      {
        label: 'Temperature (°C)',
        data: hours.map((h) => h.temp_c),
        backgroundColor: 'oklch(62.7% 0.194 149.214)',
        borderWidth: 1,
        borderRadius: 4,
      },
    ],
  }
}

const getRainChartData = (place) => {
  const hours = place.forecast?.forecastday?.[0]?.hour || []

  return {
    labels: hours.map((h) => h.time.split(' ')[1]),
    datasets: [
      {
        label: 'Rain Amount (mm)',
        data: hours.map((h) => h.precip_mm),
        backgroundColor: 'rgba(59, 130, 246, 0.75)',
        borderWidth: 1,
        borderRadius: 4,
      },
    ],
  }
}

const tempChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    title: {
      display: true,
      text: 'Temperature (°C)',
    },
  },
  scales: {
    y: {
      title: {
        display: true,
        text: '°C',
      },
    },
  },
}

const rainChartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: { display: false },
    title: {
      display: true,
      text: 'Rain Amount (mm)',
    },
  },
  scales: {
    y: {
      beginAtZero: true,
      title: {
        display: true,
        text: 'mm',
      },
    },
  },
}
</script>

<template>
  <div class="space-y-6">
    <div v-for="place in places" :key="place.location.name" class="bg-white rounded-xl shadow p-6">
      <h2 class="text-xl font-bold text-gray-800 mb-4">
        {{ place.location.name }}
      </h2>

      <div v-if="place.forecast?.forecastday?.[0]?.hour">
        <div class="h-64">
          <Bar :data="getTempChartData(place)" :options="tempChartOptions" />
        </div>

        <div class="h-64">
          <Bar :data="getRainChartData(place)" :options="rainChartOptions" />
        </div>
      </div>
    </div>
  </div>
</template>
