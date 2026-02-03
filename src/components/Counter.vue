<template>
  <div class="border rounded-lg p-6 bg-gray-50">
    <h2 class="text-2xl font-semibold text-gray-700 mb-4">計數器範例</h2>
    <div class="flex items-center justify-center space-x-4 mb-4">
      <button
        @click="counterStore.decrement"
        class="px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600 transition-colors"
      >
        -
      </button>
      <div class="text-3xl font-bold text-gray-800 min-w-[80px] text-center">
        {{ counterStore.count }}
      </div>
      <button
        @click="counterStore.increment"
        class="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 transition-colors"
      >
        +
      </button>
    </div>
    <div class="text-center text-gray-600 mb-4">
      雙倍值: {{ counterStore.doubleCount }}
    </div>
    <div class="text-center">
      <button
        @click="counterStore.reset"
        class="px-4 py-2 bg-gray-500 text-white rounded hover:bg-gray-600 transition-colors"
      >
        重置
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useCounterStore } from '@/stores/counter'

const counterStore = useCounterStore()
</script>

