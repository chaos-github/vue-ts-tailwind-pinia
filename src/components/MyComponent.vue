<template> 
    <div class="flex items-center justify-center px-4 py-4 bg-gray-100">
        <h1 class="text-4xl font-bold text-blue-600">Hello Tailwind!</h1>
        <button
            @click="counterStore.reset"
            class="px-4 py-2 bg-gray-500 text-white rounded hover:bg-gray-600 transition-colors"
        >
            重置
        </button>
    </div>
</template>

<script setup lang="ts">
import { useCounterStore } from '@/stores/counter'

const counterStore = useCounterStore()
</script>