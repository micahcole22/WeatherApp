<script setup>
defineProps({
  places: {
    type: Array,
    required: true,
  },
})

const threeDate = (dateString) => {
  const [year, month, day] = dateString.split('-')
  const dateObj = new Date(year, month - 1, day)
  return dateObj.toLocaleDateString('en-us', {
    weekday: 'short',
    month: 'short',
    day: 'numeric',
  })
}
</script>

<template>
  <div class="space-y-6">
    <div v-for="place in places" :key="place.location.name" class="bg-white rounded-xl shadow p-6">
      <h2 class="text-xl font-bold text-gray-800 mb-4">
        {{ place.location.name }} — 3-Day Forecast
      </h2>

      <div v-if="place.forecast?.forecastday?.length" class="overflow-x-auto">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="border-b border-gray-200 text-sm text--500 uppercase">
              <th class="py-3 px-4">Day</th>
              <th class="py-3 px-4">Weather Condition</th>
              <th class="py-3 px-4">High Temp</th>
              <th class="py-3 px-4">Low Temp</th>
            </tr>
          </thead>
          <tbody class="divide-y text-sm">
            <tr v-for="day in place.forecast.forecastday" :key="day.date">
              <td class="py-3 px-4 font-medium text-gray-800">
                {{ threeDate(day.date) }}
              </td>
              <td class="py-3 px-4 flex items-center gap-2 text-gray-700">
                <img :src="day.day.condition.icon" :alt="day.day.condition.text" />
                <span>{{ day.day.condition.text }}</span>
              </td>
              <td class="py-3 px-4 font-semibold text-red-600">
                {{ Math.round(day.day.maxtemp_c) }}°C
              </td>
              <td class="py-3 px-4 font-semibold text-blue-600">
                {{ Math.round(day.day.mintemp_c) }}°C
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>
