<script setup lang="ts">
import { ref } from 'vue'
import { Button } from '@/components/ui/button'

const appInfo = ref<any>(null)
const result = ref<number | null>(null)

// 單向通訊 (send)
const ipcHandle = (): void => window.electron.ipcRenderer.send('ping')

// 雙向通訊 (invoke) - 取得應用程式資訊
const getAppInfo = async () => {
  appInfo.value = await window.electron.ipcRenderer.invoke('get-app-info')
}

// 雙向通訊 (invoke) - 帶參數計算
const calculate = async () => {
  result.value = await window.electron.ipcRenderer.invoke('calculate', 10, 20)
}
</script>

<template>
  <div class="p-4 space-y-4">
    <div class="space-x-2">
      <Button @click="ipcHandle">Send Ping (單向)</Button>
      <Button @click="getAppInfo">Get App Info (雙向)</Button>
      <Button @click="calculate">Calculate 10+20 (雙向)</Button>
    </div>

    <div v-if="appInfo" class="p-4 bg-gray-100 rounded">
      <h3 class="font-bold">App Info:</h3>
      <pre>{{ JSON.stringify(appInfo, null, 2) }}</pre>
    </div>

    <div v-if="result !== null" class="p-4 bg-blue-100 rounded">
      <h3 class="font-bold">計算結果:</h3>
      <p>10 + 20 = {{ result }}</p>
    </div>
  </div>
</template>
