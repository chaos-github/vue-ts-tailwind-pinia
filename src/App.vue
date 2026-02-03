<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100">
    <div class="container mx-auto px-4 py-16">
      <div class="max-w-2xl mx-auto">
        <div class="bg-white rounded-lg shadow-xl p-8">
          <h1 class="text-4xl font-bold text-gray-800 mb-4">
            Vue + TypeScript + Tailwind + Pinia
          </h1>
          <p class="text-gray-600 mb-8">
            歡迎使用您的 Vue 專案！
          </p>
          
          <div class="space-y-6">
            <Counter />
            <UserInfo />
            <MyComponent />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import Counter from './components/Counter.vue'
import UserInfo from './components/UserInfo.vue'
import MyComponent from './components/MyComponent.vue'
</script>

