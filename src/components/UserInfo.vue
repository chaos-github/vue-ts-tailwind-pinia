<template>
  <div class="border rounded-lg p-6 bg-gray-50">
    <h2 class="text-2xl font-semibold text-gray-700 mb-4">用戶資訊範例</h2>
    
    <div v-if="userStore.user" class="space-y-4">
      <div class="bg-white p-4 rounded border">
        <p class="text-gray-700">
          <span class="font-semibold">姓名:</span> {{ userStore.user.name }}
        </p>
        <p class="text-gray-700">
          <span class="font-semibold">Email:</span> {{ userStore.user.email }}
        </p>
      </div>
      <button
        @click="userStore.clearUser()"
        class="w-full px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600 transition-colors"
      >
        清除用戶
      </button>
    </div>
    
    <div v-else class="space-y-4">
      <p class="text-gray-600 text-center">目前沒有用戶資訊</p>
      <button
        @click="setSampleUser"
        class="w-full px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600 transition-colors"
      >
        設定範例用戶
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

function setSampleUser() {
  userStore.setUser({
    name: '張三',
    email: 'zhang@example.com'
  })
}
</script>

